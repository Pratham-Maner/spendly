# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Spendly — a personal expense tracker built with Flask + Jinja2 + SQLite, plain CSS and vanilla JS (no JS framework, no frontend build step, no CSS framework). Amounts are in Indian rupees (₹).

This is a step-by-step learning project: many pieces are intentionally stubbed with comments like "students will implement this in Step N". Placeholder routes in `app.py` return plain strings, and `database/db.py` is only a comment describing what to build. Keep these stubs in place unless the task is to implement that step.

## Commands

Windows dev environment; a virtualenv lives in `venv/` (gitignored).

```bash
venv\Scripts\activate              # PowerShell/cmd  (Git Bash: source venv/Scripts/activate)
pip install -r requirements.txt
python app.py                      # dev server with debug on, at http://localhost:5001 (not 5000)
```

Tests use pytest + pytest-flask (in `requirements.txt`), but there is no `tests/` directory yet.

```bash
pytest                             # run all tests
pytest tests/test_file.py::test_name   # run a single test
```

For a quick check without a server, use Flask's test client: `python -c "from app import app; print(app.test_client().get('/').status_code)"`.

## Architecture

- **`app.py`**: the whole app, a single module with no blueprints or app factory. Templates link to routes by function name through `url_for(...)` (`landing`, `login`, `register`, …), so renaming a view function breaks links.
- **`database/db.py`**: planned to hold `get_db()` (SQLite connection with `row_factory` and foreign keys enabled), `init_db()` (`CREATE TABLE IF NOT EXISTS`) and `seed_db()`. The DB file `expense_tracker.db` is gitignored.
- **Auth**: session-based via Flask's signed `session` cookie, which stores only `user_id` and `user_name` (set in `login()`, cleared in `logout()`). Passwords are checked with werkzeug's `check_password_hash`; login failures always show the same generic "Invalid email or password." message.
- **Templates**: every page extends `templates/base.html`, which provides the session-aware navbar, footer (with links to `/terms` and `/privacy`), and blocks `title`, `head`, `flashes`, `content` and `scripts`. Page-specific CSS/JS goes into the `head` and `scripts` blocks. The `flashes` block renders flash messages globally; `login.html` and `register.html` override it with an empty block because they show flashes inside their auth card.
- **Styling**:
  - `static/css/style.css` is the global stylesheet. Its design tokens are CSS variables on `:root` (`--ink*`, `--paper*`, `--accent`, `--font-display`/`--font-body`, `--radius-*`), using DM Serif Display and DM Sans from Google Fonts. Reuse these variables when styling.
  - `static/css/landing.css` is loaded only by `landing.html`. Its classes are prefixed `lp-` so they never collide with global styles.
  - The old `.hero` and `.mock-*` rules in `style.css` are no longer used.
- **Legal pages**: `terms.html` and `privacy.html` each have the same `.legal-*` styles inline in their `head` block (duplicated, not shared).
- **Landing "See how it works" modal**:
  - The YouTube embed URL is the `data-video-src` attribute on `#video-modal`.
  - The iframe `src` is set when the modal opens and cleared when it closes, which is what stops playback.
- **`static/js/main.js`**: loaded on every page, currently empty.

## Known gaps

- Profile and the expense add/edit/delete routes are placeholder strings.
