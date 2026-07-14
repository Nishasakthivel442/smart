<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Resume Analyzer</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 800px; margin: 50px auto; padding: 20px; background: #f5f5f5; }
        h1 { color: #333; text-align: center; }
        .container { background: white; padding: 30px; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
        input[type="file"] { margin: 20px 0; }
        button { background: #007bff; color: white; padding: 12px 24px; border: none; border-radius: 5px; cursor: pointer; font-size: 16px; }
        button:hover { background: #0056b3; }
        .result { margin-top: 30px; }
        .score { font-size: 2em; font-weight: bold; color: #28a745; }
        ul { line-height: 1.8; }
        .section { margin: 20px 0; padding: 15px; background: #f9f9f9; border-left: 4px solid #007bff; }
    </style>
</head>
<body>
    <h1>🚀 AI Resume Analyzer</h1>
    <div class="container">
        <form method="POST" enctype="multipart/form-data">
            <label for="resume"><strong>Upload Resume (PDF):</strong></label><br>
            <input type="file" name="resume" accept=".pdf" required><br>
            <button type="submit">Analyze Resume</button>
        </form>

        {% if error %}
            <p style="color: red;">{{ error }}</p>
        {% endif %}

        {% if result %}
            <div class="result">
                <div class="section">
                    <h2>📊 Resume Score: <span class="score">{{ result.score }}/100</span></h2>
                </div>
                
                <div class="section">
                    <h3>🔍 Missing Skills</h3>
                    <ul>{% for skill in result.missing_skills %}<li>{{ skill }}</li>{% endfor %}</ul>
                </div>
                
                <div class="section">
                    <h3>✅ ATS Compatibility: {{ result.ats_compatibility.score }}/100</h3>
                    <ul>{% for tip in result.ats_compatibility.tips %}<li>{{ tip }}</li>{% endfor %}</ul>
                </div>
                
                <div class="section">
                    <h3>💼 Job Suggestions</h3>
                    <ul>{% for job in result.job_suggestions %}<li>{{ job }}</li>{% endfor %}</ul>
                </div>
            </div>
        {% endif %}
    </div>
</body>
</html>
