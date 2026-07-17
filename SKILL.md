---
name: tell-me-ok
description: Use when installing, changing, silencing, or troubleshooting Claude Code audio notification sounds on macOS - covers "no sound is playing", "sound plays too often", "change the notification sound", or replicating the yoyo/yoshi setup on a new machine.
---

# tell-me-ok

Audio cues for Claude Code on macOS. Two sounds, mapped to two harness events:

| Sound | Event | Fires when |
|-------|-------|------------|
| `yoyo.mp3` | `Notification` | Claude needs you: permission prompt, AskUserQuestion, or idle waiting |
| `yoshi.mp3` | `Stop` | Claude finishes a turn and hands control back |

**The harness plays these, not Claude.** They are hooks in `settings.json`. No agent instruction, memory, or preference can produce this behavior — only the hook config can. If sounds are wrong, the fix is always in `settings.json`.

## Install

Merge into the `hooks` key of `~/.claude/settings.json` (user scope; per-project would only fire in that project):

```json
{
  "hooks": {
    "Notification": [
      { "hooks": [{ "type": "command", "async": true,
        "command": "afplay ~/.claude/skills/tell-me-ok/yoyo.mp3 2>/dev/null || true" }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "async": true,
        "command": "afplay ~/.claude/skills/tell-me-ok/yoshi.mp3 2>/dev/null || true" }] }
    ]
  }
}
```

`afplay` is built into macOS — no install needed. On Linux use `paplay`/`aplay`; on Windows use PowerShell `[console]::beep` or `System.Media.SoundPlayer`.

Each part earns its place:
- `async: true` — sound plays in the background instead of stalling the turn until playback ends.
- `2>/dev/null || true` — a missing or corrupt file stays silent instead of surfacing a hook error every turn.
- Absolute or `~` path — hooks do not inherit the project working directory.

## Changing or silencing

Swap sounds by replacing the `.mp3` files in this directory, keeping the names. No config change needed.

To silence one cue, delete its event key from `hooks`. To silence everything temporarily, set `"disableAllHooks": true` in `settings.json` — note this also disables `statusLine` and every other hook.

## Verify before trusting

Pipe-test the raw command; hooks receive JSON on stdin:

```bash
echo '{}' | afplay ~/.claude/skills/tell-me-ok/yoshi.mp3 && echo OK
```

Then confirm the JSON parses and the commands are where the harness will look:

```bash
python3 -c "import json;print(json.load(open('$HOME/.claude/settings.json'))['hooks'])"
```

A malformed `settings.json` silently disables **every** setting in the file, not just hooks — so validate after hand-editing.

## Troubleshooting

| Symptom | Cause |
|---------|-------|
| Silent, but the pipe-test plays fine | Config was added mid-session. The settings watcher only watches directories that had a settings file at startup. Open `/hooks` once to reload, or restart. |
| Silent, and pipe-test also silent | Mac volume/output device, or a moved/renamed mp3. `2>/dev/null` hides the error by design. |
| `yoshi` fires constantly | Expected. `Stop` fires on **every** turn, including one-line answers — the harness has no "big task done" event that distinguishes real work from a quick reply. |
| `yoyo` fires without a permission prompt | Expected. `Notification` also covers idle-waiting and questions, not just approvals. |

## Design note

`PermissionRequest` looks like a tighter match for "needs approval" than `Notification`, but it is a tool-matcher event whose return value can allow/deny the call. A sound hook there puts a decision-capable hook in the permission path for zero benefit. `Notification` is the read-only event built for this — prefer it.
