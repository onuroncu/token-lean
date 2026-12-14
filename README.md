# TokenLean

**Less context. Fewer redundant operations. Same engineering standards.**

TokenLean is an opt-in, session-persistent token efficiency skill for Claude Code. Inspired by Caveman, it aims to reduce avoidable input and output tokens—not just shorten replies.

> Early release (v1.1). Hook behavior has not yet been validated in a live Claude Code session. Savings vary by task; no benchmark percentage is claimed.

## Quick start

Requires macOS or Linux, Python 3.9+, Git, and a recent Claude Code version supporting the `UserPromptExpansion` and `SessionStart` hooks.

Review the source before installing:

```bash
git clone https://github.com/onuroncu/token-lean.git
cd token-lean
python3 install.py
```

Restart Claude Code, inspect the installed hooks using `/hooks`, and type:

```text
/tokenlean
```

That is it. Continue working normally in the same conversation. No need to invoke the skill on every turn.

## Commands

| Command | Behavior |
| --- | --- |
| `/tokenlean` | Enable efficiency mode for this conversation |
| `/tokenlean on` | Enable mode explicitly |
| `/tokenlean off` | Return to normal behavior |
| `/tokenlean status` | Check the tracked mode |
| `/compact` | Designed to preserve mode across compaction |
| `/resume` | Restore mode when resuming the same session ID |
| `/clear` | Reset mode; new conversations start off |

## What it optimizes

- **Responses:** concise, natural technical language.
- **Context:** reuse valid information, search before reading, inspect relevant ranges.
- **Tools:** avoid duplicate calls and unnecessary agents.
- **Terminal output:** optional bounded-output helper preserves exit status and recoverable diagnostics.
- **Code:** scoped edits instead of unsolicited rewrites or refactors.
- **Verification:** focused tests, expanding coverage when risk requires it.

Correctness, security, accessibility, repository rules and required verification always take priority over saving tokens.

## Example

```text
/tokenlean
Fix the login validation without unrelated refactoring.
Now update the error message.
/compact
/tokenlean status
/tokenlean off
```

## How it works

The skill is manually invoked. Two local Python command hooks track explicit mode changes and restore short reminders after compaction or resume. There are no extra model calls, network calls or telemetry in the hooks. No hook is registered on every ordinary prompt.

The installer copies files into `~/.claude/skills/tokenlean` (or `CLAUDE_CONFIG_DIR`), merges two hooks into user settings, and backs up existing settings and the previous skill. It does not change tool permissions. If hooks are unavailable or disabled by policy, the skill can still work conversationally, but persistence is best effort.

Session state is local, keyed by a hash of the session ID. No prompt text is recorded by the hooks.

## Update

Close Claude Code, run `git pull` in the cloned repository, then run `python3 install.py` again and restart.

## Uninstall

Close Claude Code. In the Claude config directory's `settings.json`, remove only the command hooks pointing to `skills/tokenlean/scripts/session_hook.py` under `UserPromptExpansion` and `SessionStart`. Preserve all other settings. Delete the `skills/tokenlean` directory and optionally `tokenlean-state`. Restart Claude Code.

The installer prints a backup location. Do not overwrite newer unrelated settings with an old backup.

## Verify and measure

Run `python3 -m unittest discover -s tests` for local simulation tests. In Claude Code, test on/off/status, ordinary follow-ups, compaction, resume, clear, and two independent sessions. Compare matched tasks using the same model, effort, repository and cache conditions, including task success and usage metrics. A shorter answer alone does not prove lower total token use.

## Credits

Independent implementation inspired by [Caveman](https://github.com/JuliusBrussee/caveman), [RTK](https://github.com/rtk-ai/rtk), and [Context Mode](https://github.com/mksglu/context-mode). See the official Claude Code [skills](https://code.claude.com/docs/en/skills) and [hooks](https://code.claude.com/docs/en/hooks) references.

Issues and contributions are welcome.
