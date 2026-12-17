# MEC CEE Quiz Application

This repository contains a Flask-based MEC CEE practice quiz with subject-wise question handling, session-based user access, scoring, result and leaderboard views, and administrative question-bank management.

## Stack
- Python / Flask
- Jinja templates and static assets
- JSON-file persistence for questions, users, and scores
- Werkzeug password-hashing utilities

## Run locally
```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open the local URL printed by Flask (normally http://127.0.0.1:5000).

## Data and imports
The app uses questions.json, users.json, and scores.json beside app.py. Back up these files before testing imports. Admin CSV imports expect:

```csv
subject,question,optA,optB,optC,optD,answer,difficulty,explanation
```

The answer can be an A–D option letter or the exact option text. This is a legacy local-JSON implementation, separate from the newer Supabase-backed MyQuiz app.