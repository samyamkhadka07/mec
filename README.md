# MEC CEE Quiz Application

A Flask-based MEC CEE practice quiz with subject-wise question handling, session-based access, scoring, results, leaderboard views, and administrative question-bank management.

## Stack
- Python / Flask
- Jinja2 templates
- JSON-file persistence for questions, users, and scores
- Werkzeug password-hashing utilities

## Local setup

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

The Flask development server uses port 5000 by default.

## Data and imports

The app uses questions.json, users.json, and scores.json beside app.py. Back up these files before testing imports. Admin CSV imports expect:

```csv
subject,question,optA,optB,optC,optD,answer,difficulty,explanation
```

The answer can be an A–D option letter or the exact option text.

## Known runtime blocker

The Flask instance is configured to load templates from a `templates/` directory, but this repository currently stores its HTML files at the root and does not contain that directory. Routes that call `render_template` will fail with `TemplateNotFound` until the template path or folder structure is corrected. No runtime screenshot is included because the UI could not be launched successfully.

This is a legacy local-JSON implementation, separate from the newer Supabase-backed MyQuiz app.