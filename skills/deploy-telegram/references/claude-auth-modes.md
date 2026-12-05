# Claude Code authentication modes (OAuth vs Console API key)

Claude Code authenticates to Anthropic in one of two ways. A deployment
uses **exactly one** of them — never both on the same machine. This
document is the canonical reference for the deploy-telegram skill; the
platform overlays (`platforms/linux.md`, `platforms/macos.md`,
`platforms/windows.md`) link here instead of repeating it.

## The two modes

| | A. OAuth token (subscription) | B. Console API key (metered) |
|---|---|---|
| Credential | `CLAUDE_CODE_OAUTH_TOKEN` environment variable | Console API key |
| Where it lives | Exported by the daemon launcher (`start-claude.sh` / `start-claude.ps1`, or a launchd plist / systemd unit / Scheduled Task environment) | Either (a) `/login` in the Claude Code UI, stored as `primaryApiKey` in `~/.claude.json` (Windows: `%USERPROFILE%\.claude.json`), or (b) `ANTHROPIC_API_KEY` environment variable from a 0600 env file read by the launcher |
| How to obtain | `claude setup-token` on a machine with a browser | Anthropic Console — create a key, then either run `/login` in the daemon pane and choose Console, or put it in the launcher's env file |
| Billing | Subscription (Pro / Team), no per-call metering | Per API call |
| Organization policy | Can be disabled by the organization (see below) | Not affected |
| Survives a restart | The launcher re-injects it on every start | `/login`-stored key persists in `~/.claude.json`; env-variable path depends on the launcher |

### Mode A risk: organization can disable subscription access

An organization may disable "Claude subscription access for Claude Code".
When it does, an OAuth-authenticated daemon fails at **process startup**
with:

```text
Your organization has disabled Claude subscription access for Claude Code
· Use an Anthropic API key instead, or ask your admin to enable access
```

The policy is re-fetched on every process restart (an in-process `/clear`
does not re-fetch it), so a restart is the moment the failure appears —
see [`troubleshooting.md`](./troubleshooting.md), "subscription access
disabled after a restart", and [`session-rotation.md`](./session-rotation.md).
There is no self-serve toggle to re-enable it; it must be lifted
server-side (Anthropic Support) or avoided by switching to mode B.

## The rule: one machine, one credential

**OAuth and Console API key are mutually exclusive on one machine.**
If both are present, the environment variable's OAuth token shadows the
`/login`-stored key — and if that OAuth path is itself disabled by the
organization, the daemon has no working credential at all: the OAuth token
blocks the key, and the OAuth token itself cannot authenticate.

The same exclusivity applies inside mode B: use **either** the
`/login`-stored `primaryApiKey` **or** `ANTHROPIC_API_KEY`, not both.
The env-file path is preferred for daemon deployments: a `/login`-stored
key is easy to lose on a home-directory migration or container rebuild,
while the env file is managed by the deploy.

## How to tell which mode a machine is in (diagnosis)

Check variable **names only** — never print or paste a credential value.

| # | Check | How | What a hit means |
|---|---|---|---|
| 1 | Daemon process environment | Linux/macOS: read the daemon process's environment (`/proc/<pid>/environ`, or `ps eww -p <pid>`) and look for `CLAUDE_CODE_OAUTH_TOKEN` and `ANTHROPIC_API_KEY`. Windows: inspect the Scheduled Task / launcher script's environment, or the running process's environment in PowerShell. Docker: `docker exec <container> printenv`, or read `/proc` inside the container | OAuth present = the launcher injects it |
| 2 | `/login`-managed key | Check whether the `primaryApiKey` field **exists** in `~/.claude.json` (Windows: `%USERPROFILE%\.claude.json`). Presence only — do not read the value | Present = a key was stored via `/login` |
| 3 | UI warning | On daemon start the pane shows `Both CLAUDE_CODE_OAUTH_TOKEN and /login managed key set · auth may not work as expected`, with advice to unset `CLAUDE_CODE_OAUTH_TOKEN` to use the `/login` key | Dual credentials confirmed |
| 4 | Org-disabled error | The pane shows `Your organization has disabled Claude subscription access for Claude Code` | The OAuth path is dead; keeping OAuth is useless |

Decision: check 1 and check 2 both hit (or check 3 appears) → dual-credential
conflict. Check 4 on top → the OAuth leg is dead, so the fix can only be
"drop OAuth, keep the API key" (see below).

## Switching modes

### OAuth → API key (the common direction)

1. Stop the daemon (kill the tmux session, or stop the launchd service /
   Scheduled Task / container).
2. **Delete the OAuth injection** from the launcher — remove the whole
   `export CLAUDE_CODE_OAUTH_TOKEN=...` line from `start-claude.sh` /
   `start-claude.ps1` (or the launchd plist / Task environment). Do not
   leave an empty `export`. Check **every** injection point: the launcher
   and, on macOS, the plist; on Windows, the Task / wrapper script; in
   Docker, `entrypoint.sh` — a missed one brings the conflict back on the
   next restart.
3. **Confirm a key exists**: `~/.claude.json` already has `primaryApiKey`
   (field presence only), or put `ANTHROPIC_API_KEY` in the 0600 env file
   the launcher reads. If neither exists, run `/login` in the daemon pane,
   choose Console, and enter the key once. Pick one storage location, not
   both.
4. Start the daemon and re-run the four diagnosis checks: no OAuth in the
   process environment, no dual-credential warning in the pane, and a test
   message answered.
5. **Restart once more and re-check** (a manual restart simulates the
   scheduled restart). The launcher runs on every restart — this is where
   a missed injection point shows up.

### API key → OAuth (symmetric)

Remove the key's storage (`/logout`, or delete `ANTHROPIC_API_KEY` from
the env file), then add the OAuth export back to the launcher. The
one-credential rule applies in this direction too.

### What does NOT fix a dual-credential conflict

- Unsetting the variable in a running process only: the next restart
  re-runs the launcher and re-injects it. The fix must land in the
  launcher (or plist / Task / entrypoint).
- Re-running `/login` while the environment is still dirty: with
  `CLAUDE_CODE_OAUTH_TOKEN` present, `/login` may demand the key again or
  report `Login interrupted`. Clean the environment first, then re-login.
- Reinstalling the plugin or rebuilding the daemon: the conflict is in
  the credentials, not the install.

## Deploy-time check

On a new deploy or reinstall, run diagnosis checks 1 + 2 before handing
the deployment over, and confirm only one credential is present.
