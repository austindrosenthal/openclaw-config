---
name: create-slack-agent
description: Create a new OpenClaw agent with a paired Slack bot end-to-end. Use when asked to add a new agent to Slack, set up a Slack bot for an agent, connect an agent to a Slack workspace, or migrate an existing agent to Slack. Covers Slack app creation via Manifest API, app-level token generation, workspace installation, OpenClaw agent config, channel binding, and gateway restart. Requires browser access for 3 manual Slack UI steps (config token generation, app-level token creation, OAuth install).
---

# Create Slack Agent

End-to-end procedure to create an OpenClaw agent paired with a Slack bot in a workspace.

## Prerequisites

- OpenClaw running (`openclaw status` shows gateway running)
- Python 3.9+
- Browser access (`openclaw browser`) logged into Slack workspace
- Clone the bot creation repo if not already present:
  ```bash
  mkdir -p ~/code && cd ~/code
  git clone https://github.com/chrisbuetti/create-slack-bots.git
  ```

## Procedure

### 1. Get Slack Config Tokens (Browser)

Navigate to `https://api.slack.com/apps` → scroll to **"Your App Configuration Tokens"** → click **Generate Token** → select workspace.

Extract tokens from the page using React fiber walking:

```javascript
// Access token - found as React fiber key on table row
const row = document.querySelector("table tbody tr");
const fiber = Object.keys(row).find(k => k.startsWith("__reactFiber"));
let node = row[fiber];
function walk(n, d) {
  if (!n || d > 15) return;
  if (n.key && typeof n.key === "string" && n.key.startsWith("xoxe")) tokens.push(n.key);
  if (n.child) walk(n.child, d+1);
  if (n.sibling) walk(n.sibling, d);
}
walk(node, 0); // Returns access token (xoxe.xoxp-...)
```

```javascript
// Refresh token - intercept copy button click
const origExec = document.execCommand;
let captured = "";
document.execCommand = function(cmd) {
  if (cmd === "copy") captured = window.getSelection().toString();
  return origExec.apply(document, arguments);
};
navigator.clipboard.writeText = function(t) { captured = t; return Promise.resolve(); };
const btn = document.querySelector('button[aria-label="Copy refresh token"]');
btn.dispatchEvent(new MouseEvent("click", {bubbles: true, cancelable: true}));
// captured = refresh token (xoxe-1-...)
```

**Config tokens rotate on every API call.** Always save the new refresh token from output.

### 2. Create the Slack App (CLI)

```bash
cd ~/code/create-slack-bots
export SLACK_CONFIG_TOKEN="xoxe.xoxp-..."
export SLACK_CONFIG_REFRESH_TOKEN="xoxe-1-..."
python3 create_bot.py --name "<AgentName>" --display-name "<agent-name>"
```

**Save from output:** App ID, Client ID, Client Secret, Signing Secret, **new refresh token**.

### 3. Fix Manifest (CLI)

The default manifest has two issues that need fixing:
- `incoming-webhook` scope blocks OAuth install (requires a redirect channel)
- `home_tab_enabled: true` shows an empty Home tab on the bot — should be disabled

Fix both:

```bash
# Use the helper script to fix both issues at once
SLACK_CONFIG_REFRESH_TOKEN="xoxe-1-..." python3 scripts/fix_scopes.py <APP_ID>
```

Or manually via `apps.manifest.export` / `apps.manifest.update`:
1. Remove `incoming-webhook` from `oauth_config.scopes.bot`
2. Set `features.app_home.home_tab_enabled` to `false`
3. Validate and update

### 4. Generate App-Level Token (Browser)

Navigate to `https://api.slack.com/apps/<APP_ID>/general` → scroll to **App-Level Tokens** → click **Generate Token and Scopes** → name it "socket" → **Add Scope** → select `connections:write` → **Generate**.

Extract the `[REDACTED_SLACK_APP_TOKEN]...` token from the resulting dialog's textbox.

### 5. Install to Workspace (Browser)

Navigate to `https://api.slack.com/apps/<APP_ID>/install-on-team` → click **Install to \<Workspace\>**.

On the OAuth consent page, click **Allow**.

If the page is too heavy for snapshot, use `browser evaluate` with JS:
```javascript
const btn = document.querySelector('button[data-qa="oauth_submit_button"]')
  || Array.from(document.querySelectorAll("button")).find(b => b.textContent.trim() === "Allow");
btn.click();
```

### 6. Get Bot Token (Browser)

After install, the page shows the Bot User OAuth Token. Extract it:
```javascript
const inputs = document.querySelectorAll("input");
for (const inp of inputs) {
  if (inp.value && inp.value.startsWith("xoxb-")) return inp.value;
}
```

### 7. Configure OpenClaw Agent

For a **new agent** (skip if agent already exists):
```bash
AGENT_ID="<agent-id>"
openclaw agents add $AGENT_ID \
  --workspace ~/.openclaw/workspace-${AGENT_ID} \
  --model <provider/model> \
  --non-interactive --json
```

For the **default/main agent**, skip the `agents add` step.

### 8. Configure Slack Channel

```bash
AGENT_ID="<agent-id>"   # "main" for default agent
ACCOUNT_ID="<account-id>"  # matches the agent id, or "main" for default

ocplatform config set channels.slack.accounts.${ACCOUNT_ID}.botToken "xoxb-..."
openclaw config set channels.slack.accounts.${ACCOUNT_ID}.appToken "[REDACTED_SLACK_APP_TOKEN]..."
openclaw config set channels.slack.accounts.${ACCOUNT_ID}.groupPolicy "open"
```

### 9. Bind Agent to Channel

```bash
openclaw agents bind --agent $AGENT_ID --bind slack:${ACCOUNT_ID} --json
```

### 10. Restart Gateway

```bash
openclaw gateway restart
```

Wait ~10s, then verify:
```bash
openclaw status
openclaw channels list
ocplatform agents bindings
```

### 11. Pair the Bot Owner

After the gateway restarts, DM each bot in Slack (e.g. "hi"). The bot will respond with a pairing code. Approve it:

```bash
openclaw pairing approve slack <PAIRING_CODE>
```

To check for pending pairing requests:
```bash
ocplatform pairing list slack
```

This allows the workspace owner's Slack user ID through the bot's DM allowlist. **Do this for every bot** — each bot has its own pairing state.

After approval, DM the bot again and it should respond normally.

## Multiple Agents

When setting up multiple agents, reuse the same config tokens (they rotate per call — always use the latest refresh token). Each agent needs its own:
- Slack App (separate App ID, bot token, app token)
- OpenClaw agent entry
- Slack account entry under `channels.slack.accounts.<id>`
- Binding (`agents bind --agent <id> --bind slack:<id>`)

## Troubleshooting

| Problem | Fix |
|---|---|
| `invalid_scope` on OAuth install | Remove `incoming-webhook` from manifest scopes |
| Bot doesn't respond | Check `openclaw status` — is Slack socket connected? |
| `invalid_auth` on socket | Double-check botToken and appToken values |
| Wrong agent responds | Check bindings — accountId must match `channels.slack.accounts.<key>` |
| Gateway timeout on browser | Use `browser evaluate` with JS instead of `browser snapshot` for heavy Slack pages |
| Config token expired | Regenerate at `https://api.slack.com/apps` → "Your App Configuration Tokens" |
| Empty Home tab on bot | Disable via manifest: set `features.app_home.home_tab_enabled` to `false` |
