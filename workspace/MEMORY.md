After a gateway restart, when I come back online, I should inform Austin that I am back online.

## Email Aliases & Shortcuts
- **"personal email"** → `austin.d.rosenthal@gmail.com` (Gmail, Calendar, Drive, etc.)
- **"rose water" / "RWC" / "rwc"** → `austin@rosewatercap.com` (Google Workspace)
- When Austin says personal = gmail, when he says RWC/rose water = rosewatercap

## Email Signatures
- **RWC (`austin@rosewatercap.com`)**: Has an HTML signature with RWC logo, "Austin Rosenthal | Co-Founder & Principal", mobile (561) 324-8834, email, meeting link, website. Gmail API does NOT auto-append signatures — must include the signature HTML in the body when sending emails.
- **Personal (`austin.d.rosenthal@gmail.com`)**: No signature configured.

## Google OAuth / gog Setup (2026-04-08)

### Austin's Setup
- Google Cloud project: `pavsworld` (project number: `253528045046`)
- Account: `austin.d.rosenthal@gmail.com` (same as `austindrosenthal@gmail.com` — dots don't matter in Gmail)
- OAuth client ID: `253528045046-42g75pj8hq9981q6bm9h7lv1dahcrrik.apps.googleusercontent.com`
- OAuth client name: `gog`, type: Desktop app
- gog CLI installed via `brew install steipete/tap/gogcli` (v0.12.0)
- Services authorized: gmail, calendar, drive, contacts, sheets, docs
- gog config location: `~/Library/Application Support/gogcli/config.json`
- Credentials file stored at: `~/Library/Application Support/gogcli/credentials.json`
- APIs enabled so far: Gmail, Drive. **Still need to enable**: Calendar, Contacts (People), Sheets, Docs
- Test user added: `austindrosenthal@gmail.com`

### Key Lessons Learned
1. **Gmail dot equivalence**: `austindrosenthal@gmail.com` = `austin.d.rosenthal@gmail.com`. Google OAuth returns the dotted canonical version. Always use the dotted version with `gog auth add` or it rejects with email mismatch.
2. **Client secrets can't be re-downloaded**: Google changed their policy. Must capture the secret from the "Copy to clipboard" button text in the browser snapshot during/after creation.
3. **Google APIs must be individually enabled**: Each service (Gmail, Drive, Calendar, etc.) requires its API enabled in the project. Without it, gog returns `403 accessNotConfigured`.
4. **Test users are required**: Unverified apps block non-test-users from OAuth consent. Must add users on the Audience page.
5. **Browser automation gotchas**: GCP uses Angular Material — checkboxes often lack refs (use JS evaluate), email fields need Enter pressed to create chips, page loads are slow (sleep 3-4 before snapshots), Download JSON button often times out.
6. **gog auth add must stay running**: It starts a temp local HTTP server for the OAuth callback. If killed before callback, tokens are lost.

### Skill Created
- Created `authenticate-google-user` skill at `skills/authenticate-google-user/`
- Contains full step-by-step guide with references for API URLs and browser gotchas
- Austin wants to reuse this for setting up other Google users

## OpenClaw Config Notes (2026-04-08)
- Logging level: `trace` (in config file, controls log files at `/tmp/openclaw/`)
- Ack reactions: `👀` with scope `all` and `removeAckAfterReply: true`
- Verbose mode: separate from logging, controls emoji tool summaries in chat (`/verbose on|off|full`)
- Model: `anthropic/claude-opus-4-6` via local proxy at `127.0.0.1:18801`
- Two agents: `main` (me/Joey) and `gabe` (Gemini 3.1 Pro)
- Channels: Slack + Telegram, with separate accounts for main and gabe
