# Python Optimization Project Template

Use this template to create new projects with a stable, reproducible developer setup.

Quick setup

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install --upgrade pip
.venv\Scripts\python -m pip install -r requirements.txt
# to pin exact versions after adding extras:
.venv\Scripts\python -m pip freeze > requirements.lock
```

Recommended files included

- `.gitignore` (ignores `.venv/`, caches)
- `requirements.txt` (unpinned developer tools)
- `requirements.lock` (pinned versions for reproducibility)
- `.vscode/settings.json` (formatter, linter, save actions)

When starting a new project, copy this template, create the `.venv`, then install from `requirements.lock` for exact reproducibility.
