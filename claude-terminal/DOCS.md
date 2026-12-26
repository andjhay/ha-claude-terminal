# Claude Terminal (andjhay)

Claude Code in a web terminal, as a Home Assistant add-on. A trimmed fork of [heytcass/home-assistant-addons](https://github.com/heytcass/home-assistant-addons).

## Differences from upstream

- Built locally on your device from this repository; no prebuilt image is pulled.
- Only `/config` is mounted.
- The bundled ha-mcp server and uv are removed.
- Supervisor API role is `homeassistant` instead of `manager`: Claude can read Core logs and restart, stop, update and configure Home Assistant Core through the Supervisor, but cannot manage other add-ons, backups, the host, network or OS (the add-on list in HA Smart Context is therefore omitted).
- A personal rules file is installed as `~/.claude/CLAUDE.md` on first start (see `scripts/user-rules.md`). Edit it in the terminal afterwards; later starts never overwrite it.

## About

This add-on runs Anthropic's [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI in a browser-based terminal (ttyd + tmux) with your Home Assistant configuration mounted. Open it from the sidebar, log in once, and ask Claude to write automations, debug YAML, or manage your setup.

## Installation

1. Add this repository to your Home Assistant add-on store
2. Install the Claude Terminal add-on
3. Start the add-on
4. Click "OPEN WEB UI" to access the terminal
5. On first use, run through the OAuth login: a **"Claude Code login"** notification with a clickable authorize link appears in Home Assistant (bell icon) within a few seconds. Open it, authorize, and paste the code you get back into the terminal

Your credentials are stored under `/data` and persist across restarts and add-on updates, so you won't need to log in again.

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `auto_launch_claude` | `true` | Start Claude immediately when the terminal opens. Set to `false` to get a shell instead (run `claude` yourself). |
| `claude_auto_update` | `true` | Keep Claude Code current: installs the official native build into `/data` and updates it in the background on each startup. |
| `working_directory` | `""` | Directory the terminal session starts in (default `/config`), e.g. `/config/ai_repo`. Claude asks its one-time folder-trust question on first use of a new directory. A non-existent path falls back to `/config` with a warning. |
| `claude_code_oauth_token` | `""` | Long-lived token from `claude setup-token`, for non-interactive authentication — useful when the OAuth browser flow is impractical. Note: token auth cannot establish [Remote Control](https://code.claude.com/docs/en/remote-control) sessions; use the normal login for that. Stored in the add-on configuration (masked in the UI, but included in HA backups like all add-on options). |
| `dangerously_skip_permissions` | `false` | Launch Claude with `--dangerously-skip-permissions` (no confirmation prompts). **Read the security note below.** |
| `enable_remote_control` | `false` | Launch Claude with `--remote-control`, so the same session also appears as "Home Assistant" in the Claude mobile app and at [claude.ai/code](https://claude.ai/code), where you can drive it from another device. The terminal keeps working as usual. Requires a normal claude.ai login (Pro/Max/Team/Enterprise) — not `claude_code_oauth_token` or an API key. Claude asks a one-time "Enable Remote Control?" question per directory. No effect in shell mode. |
| `claude_extra_args` | `""` | Extra flags appended to every Claude launch, e.g. `--model claude-sonnet-5`. Parsed like a shell command line, so quoting works: `--append-system-prompt 'be terse'` arrives as one argument. |
| `ha_smart_context` | `true` | Generate a CLAUDE.md with your HA system info so Claude knows your setup. |
| `persistent_apk_packages` | `[]` | APK packages reinstalled on every startup. |
| `persistent_pip_packages` | `[]` | Python packages reinstalled on every startup. |

## Usage

With default settings, Claude launches automatically inside a tmux session named `claude`. Navigating away in Home Assistant and coming back reattaches to the same session — your conversation survives.

Useful commands (in shell mode, or after exiting Claude):

```bash
claude          # start Claude Code
claude -c       # continue the most recent conversation
claude -r       # pick a past conversation to resume
claude-doctor   # diagnose network, auth, and environment issues
claude-login-url   # save the OAuth login URL to /config (see Troubleshooting)
persist-install apk htop   # install packages that survive restarts
ha-context      # refresh the Home Assistant context file
```

### Terminal tips

- **Scrolling**: use the mouse wheel — tmux copy-mode opens automatically. Press `q` to jump back to the bottom.
- **Copying**: drag to select. When you let go, the selection is copied to your clipboard and a small "Copied to clipboard" message appears in the corner. This works for Claude Code's own copy actions too (such as "press c to copy").
- **If the browser blocks it** (the message says so instead; most likely over plain-HTTP Home Assistant, where browsers restrict clipboard access): hold **Shift** while you drag (**Option** on macOS). That bypasses tmux and uses the browser terminal's own selection, which is copied as soon as you release (a ✂ flashes). Wrapped lines are copied with line breaks, so rejoin long ones (like URLs) by hand.
- **Your own tmux settings**: put them in `~/.tmux.local.conf` (`/data/home/.tmux.local.conf`). `~/.tmux.conf` is rewritten from the add-on on every start, and it sources `~/.tmux.local.conf` last, so your settings win and survive restarts.
- **Pasting**: use `Ctrl+Shift+V` (or right-click, depending on browser).
- **New line without sending**: `Shift+Enter` inserts a line break in Claude's prompt (the terminal sends `\` + Enter for it, which Claude Code treats as a newline). `/terminal-setup` isn't needed and can't configure this browser terminal.
- **Esc on phones and tablets**: on a touchscreen an **Esc** button sits in the top-right corner. Tap it to send Escape, for example to close a Claude Code dialog or stop a reply. The on-screen keyboard stays open. The button does not appear with a mouse.

### File access

The terminal starts in `/config` (your Home Assistant configuration). Nothing else is mounted: other add-ons' configuration directories (`/addon_configs`, which hold for example Matter and Thread credentials), `/share`, `/media`, `/backup` and `/ssl` are deliberately left out.

## Security notes

**This add-on gives Claude a lot of power by design**: it runs as root in its container, has read/write access to `/config`, and can control devices and modify automations through the Home Assistant API.

**`dangerously_skip_permissions` removes the last human checkpoint.** With it enabled, a misunderstanding — or a prompt injection in any file or web page Claude reads — can modify your HA configuration or actuate devices without asking you first. Leave it off unless you understand and accept that trade-off. A warning banner is printed in the add-on log whenever it is active.

**Only administrators can open the terminal, on Supervisor 2026.10.2 or newer.** This add-on sets `panel_admin: true`. Since Supervisor 2026.10.2 ([supervisor#7308](https://github.com/home-assistant/supervisor/pull/7308)) the Supervisor enforces that flag on every ingress request, so a non-admin account gets `403 Forbidden` even with the direct URL, and the Supervisor log shows `Ingress access to ... denied for non-admin user`. On older Supervisor versions `panel_admin` only hid the sidebar entry and any signed-in user could reach the terminal through its ingress URL. Check your version under Settings → About. Any administrator account, and anyone who can sign in as one, still gets a root shell in this container that can write anywhere in `/config` and drive the Home Assistant API, so protect admin accounts with a strong password and two-factor authentication.

**The terminal answers only to Home Assistant's ingress proxy.** All add-ons share one internal Docker network, so the terminal process itself (ttyd, which has no login of its own) listens on loopback only, and a small nginx in front of it accepts connections from the Supervisor's ingress address (`172.30.32.2`) and refuses everything else. Other add-ons on your system can't open a shell here.

**Publishing port 7681 exposes an unauthenticated root shell.** The port is closed by default and ingress does not need it. If you map it to your host anyway, the add-on opens the terminal to every client (and logs a warning at startup): anyone who can reach that port on your network, and any other add-on, gets the same shell with no Home Assistant account involved at all. Leave it unset unless the port is firewalled off and you accept that.

## Troubleshooting

- **Logging in**: use the link in the **"Claude Code login"** Home Assistant notification rather than copying the URL out of the terminal. The URL is long enough that the terminal wraps it, and both link detection and copying across the wrap can corrupt it — a damaged `state` or `code_challenge` gets you "Invalid request format" or `OAuth error: Request failed with status code 400`. The notification dismisses itself once you're logged in. If it never appears, open a second tmux window (`Ctrl+B` then `C`), run `claude-login-url`, and copy the URL from `/config/claude-login-url.txt` via the File Editor add-on or Samba (switch back with `Ctrl+B` then `L`; delete the file afterwards).
- **Login still fails with a 400**: the code you paste back is single-use and short-lived, and only works in the same `claude` process that printed the URL — so paste it promptly, and start over with a fresh `/login` if the add-on restarted in between. When you paste, Claude masks the code and shows its last few characters; that's normal, and no particular length is expected. If the browser flow keeps failing, skip it: run `claude setup-token` on any machine with a browser, put the token in the `claude_code_oauth_token` option, and restart the add-on (no Remote Control with token auth).
- **Claude exits immediately or behaves oddly**: restart the add-on so the background auto-updater can fetch the latest Claude Code; check the add-on log for update messages.
- **Diagnostics**: run `claude-doctor` in the terminal for connectivity, memory, and environment checks.
- **Authentication problems**: run `/logout` inside Claude, then `/login` again.
- **Old backups too large?** Versions before 2.3.0 accumulated an npm cache in the add-on's data directory (up to several GB). 2.3.0 removes it automatically on first boot — take a fresh backup after upgrading. Caches and the self-updating Claude Code binary are also left out of backups; after a restore the add-on runs its bundled Claude Code and reinstalls the current one in the background.

## Credits

This add-on was created with the assistance of Claude Code itself! The development process, debugging, and documentation were all completed using Claude's AI capabilities - a perfect demonstration of what this add-on can help you accomplish.
