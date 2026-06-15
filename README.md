# ginug

A session-handover skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). When a working session has run its course — the context window is filling up, the work is at a natural stopping point, or you want to continue later — `ginug` consolidates everything meaningful from the session into a single, durable markdown file and hands you a ready-to-paste restart prompt for the next session.

It's the deliberate counterpart to letting a conversation degrade until auto-compaction kicks in: you choose the stopping point, and you walk away with a clean knowledge file instead of a lossy summary.

## What it does

- Extracts the session's progress, decisions, failed approaches, state changes, and next steps.
- Writes them into one canonical markdown file per workstream (default: `docs/handoffs/<slug>.md`), merging with any existing file rather than clobbering it.
- Verifies state from `git status` / `git log` rather than trusting a saturated context's memory.
- Prints a self-contained restart prompt **inline** (so it survives a cleared clipboard) and copies it to the system clipboard as a convenience.

## Install

**One command** (recommended):

```sh
npx degit fredhead88/ginug ~/.claude/skills/ginug
```

**Manual:** download `SKILL.md` from this repo and place it at `~/.claude/skills/ginug/SKILL.md`.

Either way, restart Claude Code (or reload skills) so it picks up the new skill.

## How to use it

Just say one of:

- `ginug`
- "wrap up the session"
- "let's pick this up later"
- "context is getting long"

Claude consolidates the session, saves the handover file, and prints the restart prompt. To resume next time: start a fresh session and paste the prompt (it points the new session at the handover file).

## The handover file

Each workstream gets one file with a stable structure — Status, Goal, Current State, Active Problems, Key Decisions, Next Steps, Reference, and a capped Session Log. It's designed to be a clean current-state document, not an ever-growing transcript, so it stays small enough to drop straight into a new session's context.

## License

MIT — see [LICENSE](LICENSE).
