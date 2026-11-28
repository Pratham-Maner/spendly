# Spec: Login and Logout

## Overview
Implement session-based authentication so registered users can sign in and out of Spendly. This step upgrades the stub `GET /login` route to accept a POST, look up the user by email, verify the password hash with werkzeug, and store the user's id and name in Flask's signed `session` cookie. It also replaces the `/logout` placeholder string with a real handler that clears the session. The navbar becomes session-aware, showing "Sign in / Get started" to visitors and the user's name plus "Sign out" to logged-in users. Every later logged-in feature (profile, expense add/edit/delete) depends on knowing who the current user is, which this step provides.

## Depends on
- Step 01 — Database setup (`users` table, `get_db()`)
- Step 02 — Registration (`create_user()`, `app.secret_key`, flash message styling in `login.html`)

## Routes
- `GET /login` — render the sign-in form; if already logged in, redirect to `url_for('profile')` — public (exists, upgrade it)
- `POST /login` — validate credentials, set `session["user_id"]` and `session["user_name"]`, flash a welcome message, redirect to `url_for('profile')` — public
- `GET /logout` — clear the session, flash "You have been signed out.", redirect to `url_for('landing')` — logged-in (if not logged in, just redirect to landing) (exists as placeholder, replace it)

Also update `GET /register` and `POST /register`: if already logged in, redirect to `url_for('profile')`.

## Database changes
No database changes. The existing `users` table (id, name, email, password_hash, created_at) already stores everything needed.

A new DB helper must be added to `database/db.py`:
- `get_user_by_email(email)` — returns the matching `users` row (`sqlite3.Row`) or `None`. Uses a parameterised `SELECT`, opens and closes its own connection like `create_user()`.

## Templates
- **Create:** none
- **Modify:**
  - `templates/login.html` — change the form `action` from hardcoded `/login` to `{{ url_for('login') }}`; keep the submitted email in the input (`value="{{ email or '' }}"`) when re-rendering after a failed attempt; keep all existing visual design and flash display
  - `templates/base.html` — make `.nav-links` session-aware:
    - Logged out: existing "Sign in" and "Get started" links
    - Logged in: the user's name (`session.user_name`) and a "Sign out" link to `url_for('logout')`
    - Also change the footer's hardcoded `/terms` and `/privacy` hrefs to `url_for('terms')` / `url_for('privacy')`

## Files to change
- `app.py` — import `session`; upgrade `login()` to `GET` + `POST`; implement `logout()`; add already-logged-in redirects to `login()` and `register()`
- `database/db.py` — add `get_user_by_email()`
- `templates/login.html` — form action via `url_for`, preserve email value
- `templates/base.html` — session-aware navbar, `url_for` footer links
- `static/css/style.css` — only if needed for the navbar user name (e.g. a `.nav-user` class) using existing CSS variables
- `CLAUDE.md` — remove the "Known gaps" bullets that this step fixes (`/login` GET-only, logout placeholder)

## Files to create
None.

## New dependencies
No new dependencies. Uses Flask's built-in `session` and `werkzeug.security.check_password_hash` (already installed).

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only — never use f-strings or string concatenation in SQL
- Passwords hashed with werkzeug — verify with `check_password_hash`, never compare plaintext
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- Use `url_for()` for every internal link — never hardcode URLs
- Normalise the email exactly as registration does: `.strip().lower()`
- On any login failure (empty fields, unknown email, wrong password) re-render `login.html` with the same generic message "Invalid email or password." — never reveal whether the email exists
- Store only `user_id` and `user_name` in the session — never the password hash or full row
- Call `session.clear()` before setting the session on login, and on logout
- Do not implement the profile page itself — redirect to the existing `profile` placeholder (Step 4)
- Do not add a `login_required` decorator yet unless needed; protecting routes belongs to the steps that build them
- Leave the remaining placeholder routes (`profile`, expense add/edit/delete) untouched

## Definition of done
- [ ] `GET /login` renders the sign-in form without errors
- [ ] Signing in with `demo@spendly.com` / `demo123` redirects to `/profile` and the navbar shows "Demo User" and "Sign out"
- [ ] Signing in with mixed-case or padded email (e.g. `  Demo@Spendly.com `) still succeeds
- [ ] Signing in with a wrong password re-renders the form with "Invalid email or password.", and the email field keeps its value
- [ ] Signing in with an unregistered email shows the same "Invalid email or password." message
- [ ] Submitting with an empty field shows the error and does not log in
- [ ] A user created via `/register` can then sign in with their new credentials
- [ ] Visiting `/login` or `/register` while logged in redirects to `/profile`
- [ ] Clicking "Sign out" clears the session, redirects to `/`, shows "You have been signed out.", and the navbar returns to "Sign in / Get started"
- [ ] Visiting `/logout` while logged out redirects to `/` without an error
- [ ] Footer "Terms and Conditions" and "Privacy Policy" links still work
