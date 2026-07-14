from flask import Flask, render_template, request, redirect, url_for, flash, send_file
from flask_sqlalchemy import SQLAlchemy
from flask_login import LoginManager, UserMixin, login_user, logout_user, login_required, current_user
from werkzeug.security import generate_password_hash, check_password_hash
from datetime import date
import pandas as pd
import os
import pdfkit

app = Flask(__name__)
app.config["SECRET_KEY"] = "mini-project-secret-key"
app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///attendance.db"
app.config["SQLALCHEMY_TRACK_MODIFICATIONS"] = False
app.config["UPLOAD_FOLDER"] = "uploads"

os.makedirs(app.config["UPLOAD_FOLDER"], exist_ok=True)

db = SQLAlchemy(app)
login_manager = LoginManager(app)
login_manager.login_view = "login"

# ---------- Models ----------
class User(UserMixin, db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)
    password_hash = db.Column(db.String(256), nullable=False)
    role = db.Column(db.String(20), nullable=False)  # 'admin' or 'student'

    def set_password(self, password):
        self.password_hash = generate_password_hash(password)

    def check_password(self, password):
        return check_password_hash(self.password_hash, password)

class Attendance(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    student_id = db.Column(db.Integer, db.ForeignKey("user.id"), nullable=False)
    student = db.relationship("User", backref="attendances")
    date = db.Column(db.Date, nullable=False)
    present = db.Column(db.Boolean, default=False)

    __table_args__ = (db.UniqueConstraint("student_id", "date", name="uq_student_date"),)

@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))

# ---------- Helpers ----------
def attendance_percentage(student_id):
    total = Attendance.query.filter_by(student_id=student_id).count()
    if total == 0:
        return 0.0
    present = Attendance.query.filter_by(student_id=student_id, present=True).count()
    return round((present / total) * 100, 2)

# ---------- Routes ----------
@app.route("/")
def index():
    if current_user.is_authenticated:
        if current_user.role == "admin":
            return redirect(url_for("admin_dashboard"))
        return redirect(url_for("student_dashboard"))
    return redirect(url_for("login"))

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        username = request.form["username"]
        password = request.form["password"]
        user = User.query.filter_by(username=username).first()
        if user and user.check_password(password):
            login_user(user)
            flash("Logged in successfully.", "success")
            if user.role == "admin":
                return redirect(url_for("admin_dashboard"))
            return redirect(url_for("student_dashboard"))
        flash("Invalid credentials.", "danger")
    return render_template("login.html")

@app.route("/logout")
@login_required
def logout():
    logout_user()
    flash("Logged out.", "info")
    return redirect(url_for("login"))

# Admin
@app.route("/admin")
@login_required
def admin_dashboard():
    if current_user.role != "admin":
        return redirect(url_for("login"))
    students = User.query.filter_by(role="student").all()
    return render_template("admin_dashboard.html", students=students)

@app.route("/admin/mark-attendance", methods=["GET", "POST"])
@login_required
def mark_attendance():
    if current_user.role != "admin":
        return redirect(url_for("login"))
    today = date.today()
    if request.method == "POST":
        for key, value in request.form.items():
            if key.startswith("student_"):
                sid = int(key.split("_")[1])
                present = (value == "present")
                att = Attendance.query.filter_by(student_id=sid, date=today).first()
                if att:
                    att.present = present
                else:
                    att = Attendance(student_id=sid, date=today, present=present)
                    db.session.add(att)
        db.session.commit()
        flash("Attendance marked.", "success")
        return redirect(url_for("admin_dashboard"))

    students = User.query.filter_by(role="student").all()
    existing = {a.student_id: a.present for a in Attendance.query.filter_by(date=today).all()}
    return render_template("mark_attendance.html", students=students, existing=existing, today=today)

@app.route("/admin/students")
@login_required
def student_list():
    if current_user.role != "admin":
        return redirect(url_for("login"))
    students = User.query.filter_by(role="student").all()
    data = []
    for s in students:
        data.append({
            "id": s.id,
            "name": s.username,
            "percentage": attendance_percentage(s.id)
        })
    return render_template("student_list.html", students=data)

@app.route("/admin/import-excel", methods=["POST"])
@login_required
def import_excel():
    if current_user.role != "admin":
        return redirect(url_for("login"))
    file = request.files.get("file")
    if not file or file.filename == "":
        flash("No file selected.", "danger")
        return redirect(url_for("admin_dashboard"))
    try:
        df = pd.read_excel(file)
        # Expect columns: username, password
        for _, row in df.iterrows():
            username = str(row["username"]).strip()
            password = str(row["password"]).strip()
            if not User.query.filter_by(username=username).first():
                student = User(username=username, role="student")
                student.set_password(password)
                db.session.add(student)
        db.session.commit()
        flash("Students imported.", "success")
    except Exception as e:
        flash(f"Import failed: {e}", "danger")
    return redirect(url_for("admin_dashboard"))

@app.route("/admin/export-excel")
@login_required
def export_excel():
    if current_user.role != "admin":
        return redirect(url_for("login"))
    students = User.query.filter_by(role="student").all()
    data = []
    for s in students:
        data.append({
            "id": s.id,
            "username": s.username,
            "attendance_percentage": attendance_percentage(s.id)
        })
    df = pd.DataFrame(data)
    path = os.path.join(app.config["UPLOAD_FOLDER"], "attendance_report.xlsx")
    df.to_excel(path, index=False)
    return send_file(path, as_attachment=True, download_name="attendance_report.xlsx")

@app.route("/admin/pdf-report")
@login_required
def pdf_report():
    if current_user.role != "admin":
        return redirect(url_for("login"))
    students = User.query.filter_by(role="student").all()
    rows = []
    for s in students:
        rows.append({
            "name": s.username,
            "percentage": attendance_percentage(s.id)
        })
    html = render_template("report_html.html", students=rows)
    try:
        pdf = pdfkit.from_string(html, False)
        path = os.path.join(app.config["UPLOAD_FOLDER"], "attendance_report.pdf")
        with open(path, "wb") as f:
            f.write(pdf)
        return send_file(path, as_attachment=True, download_name="attendance_report.pdf")
    except Exception as e:
        flash(f"PDF failed: {e}", "danger")
        return redirect(url_for("admin_dashboard"))

# Student
@app.route("/student")
@login_required
def student_dashboard():
    if current_user.role != "student":
        return redirect(url_for("login"))
    percentage = attendance_percentage(current_user.id)
    history = Attendance.query.filter_by(student_id=current_user.id).order_by(Attendance.date.desc()).all()
    return render_template("student_dashboard.html", percentage=percentage, history=history)

# ---------- Init DB ----------
def init_db():
    with app.app_context():
        db.create_all()
        if not User.query.filter_by(username="admin").first():
            admin = User(username="admin", role="admin")
            admin.set_password("admin123")
            db.session.add(admin)

        if User.query.filter_by(role="student").count() == 0:
            for i in range(1, 6):
                s = User(username=f"student{i}", role="student")
                s.set_password("1234")
                db.session.add(s)
        db.session.commit()

if __name__ == "__main__":
    init_db()
    app.run(debug=True)
