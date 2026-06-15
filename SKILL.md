---
name: ginug
description: "End-of-session knowledge consolidation and handover. Use this skill whenever the user says 'ginug', explicitly asks for a handover prompt, says 'wrap this up', 'wrap up the session', or 'let's pick this up later'. Also trigger as a SUGGESTION (not an autonomous run) when the user says 'context is getting long' or when Claude detects context saturation (repeated tool failures on the same step, the same file re-read 3+ times, circling). This skill maintains one markdown file per subproject as the persistent knowledge layer across sessions."
---

# Ginug — Session Consolidation & Handover

## What This Is

Ginug fires when a session has run its course — the context window is saturated, the work is at a natural stopping point, or the user wants to continue later. It consolidates everything meaningful from the session into a persistent subproject markdown file, producing a clean starting point for the next session.

Ginug runs autonomously **when explicitly invoked**. No approval steps, no pausing for review. Consolidate, save, print the restart prompt inline, done (clipboard optional). For *ambient/auto-detected* triggers, see "When This Triggers" — those are suggestions, not autonomous destructive writes.

## When This Triggers

**Explicit — run autonomously, no approval:**
- User says "ginug"
- User explicitly asks for a handover or to wrap up the session
- User says "let's pick this up next time" / "let's pick this up later"

**Ambient — SUGGEST, don't autonomously overwrite:**
- User says "context is getting long," "save our progress," "session summary," "refresh/update the markdown"
- Claude detects context degradation (2+ repeated tool failures on the same step, same file re-read 3+ times, circling)

For ambient triggers, prefer `/compact` first. Ginug is the escalation when work is at a genuine stopping point, not a mid-session reset. Because ginug overwrites a file, on an ambient trigger emit a one-line offer instead of writing — e.g. *"Looks like a good ginug point — consolidate and overwrite `<file>`?"* — and run only on confirmation. If the session runs with permission prompts disabled there is no second line of defense, so the destructive write must be intentional.

## The Subproject Markdown Convention

Every subproject within a project has **one canonical markdown file** that serves as the persistent knowledge base. This file is the handover prompt — there is no separate artifact.

### What "subproject" means

A subproject is the smallest coherent workstream — usually a single feature, branch, or milestone, not the whole repo. Identify it in this order:

1. **User-named** — if the user said what this work is, use that.
2. **Git branch** — derive from the current branch (e.g. `build/m6-seo` → `m6-seo`).
3. **Dominant directory / feature touched** this session.
4. **Out-of-tree tooling** — for config or a skill edited outside any project tree (e.g. a skill in `~/.claude/skills/`), treat that tool as its own subproject and put its file next to the tool.

State the chosen subproject identity in the confirmation block so the user can correct it.

### File Location & Naming

- **Default location (Claude Code):** `docs/handoffs/<slug>.md` at the repo root, created if absent. For out-of-tree tooling, place the file next to the tool (e.g. `~/.claude/skills/ginug/handoff.md`). Use this default deterministically — **do not stop to ask** in an auto/subagent session. Asking the location is permitted **only** in a genuinely interactive session where the user is present; otherwise default and report the path in the confirmation block.
- **Naming must be scannable at a glance.** When you have 10 ginug files for the same project sitting in a folder, you should instantly be able to tell them apart.
  - **Lead with the distinguishing topic, feature, or workstream** — never the company or project name, since that's the same for all of them.
  - Good: `checkout-refactor.md`, `search-ranking-logic.md`, `csv-import-pipeline.md`
  - Bad: `myapp-checkout.md`, `myapp-ranking.md`, `myapp-import.md` — the leading characters are identical, useless for scanning
  - The folder already tells you what project these belong to. The filename tells you *which part*. Avoid bare generic slugs (`seo.md`, `pipeline.md`) that could collide with an unrelated file.

### File Structure

Every subproject markdown follows this structure:

```markdown
# [Subproject Name]

## Status
One-line summary of where things stand right now.
Last updated: YYYY-MM-DD

## Goal
What we're ultimately trying to achieve. Stable — rarely changes.

## Current State
What exists right now. What works, what doesn't. Concrete and factual.
Tag each claim with its verification level: [verified e2e: how] / [builds only] / [claimed, unconfirmed].
- Key files, paths, configurations
- What's been built / completed
- What's deployed vs local-only

## Active Problems
What's currently broken, blocked, or unresolved.
- Each problem stated clearly with enough context to pick up cold
- Include what has already been tried and failed (so the next session doesn't repeat it)

## Key Decisions Made
Decisions that constrain future work. Include the reasoning, not just the conclusion.
- "Using direct sed commands instead of Claude Code file writes because [reason]"
- "Chose X library over Y because [reason]"

## Next Steps
Prioritized list of what to do next, ordered by importance.
- Specific enough that a fresh Claude session can start executing immediately
- Include any prerequisites or dependencies between steps

## Reference
Stable information needed across sessions:
- File paths, API keys (names, not values), account identifiers
- Tech stack, versions, environment details
- Links to relevant docs or resources

## Session Log
Reverse-chronological. Keep the last 5–8 entries; roll older ones into a single "Earlier: …" line.
- 2026-03-29: Resolved drag-and-drop upload; key finding about Claude Code file write verification
- 2026-03-25: Set up React app scaffolding, chose Vite over CRA
```

## The Ginug Protocol

### Step 0: Identify the Subproject(s)

- Determine the subproject identity using the derivation rules above.
- **Enumerate every distinct subproject touched this session.** If more than one, run Steps 1–4 once per subproject; assign each piece of knowledge to the file whose workstream/paths it concerns. Don't merge unrelated work into one file (Rule 7). Step 5 then produces one restart prompt per file and Step 6 prints one `Saved:` line per file.

### Step 1: Find the Existing Subproject File

Search in order:
1. The established/recorded location for this subproject, if one exists.
2. The default folder — `docs/handoffs/` (or the tool's own directory for out-of-tree work). Glob `*.md` and match by reading each file's H1 / topic against the current subproject.

A file **matches** only if its topic is the *same workstream*. Adjacent-topic files do **not** count — never overwrite or merge into them. If a match is found, read it as the baseline. If none, this is a new file — build from scratch.

### Step 2: Extract Session Knowledge

Walk through the current conversation and extract:

| Category | What to capture |
|----------|----------------|
| **Progress** | What was accomplished this session |
| **Failures** | What was tried and didn't work, and why |
| **Decisions** | Any choices made with their reasoning |
| **Discoveries** | Things learned that affect future work (gotchas, constraints, surprising behavior) |
| **State changes** | Files created/modified, configurations changed, things deployed |
| **New problems** | Issues that surfaced but weren't resolved |
| **Verification** | What was actually tested end-to-end vs. only built vs. merely claimed |
| **Next steps** | What logically comes next based on where we stopped |

**Verify state from ground truth, not memory.** Ginug often runs under context saturation, where memory is least reliable. Before writing any state claim, run `git status` / `git log`, list changed files, and check what actually deployed — prefer those over recollection. Mark anything you can't verify as `[claimed, unconfirmed]`. "Build green" is not "done."

### Step 3: Merge and Rebuild

- **Preservation-default merge.** Carry forward every fact in the existing file **unless this session explicitly superseded or resolved it.** Replace only what changed; never drop information merely because this session didn't touch it. When unsure, keep it — failed approaches and key decisions are sticky. Build-from-scratch applies *only* when no prior file exists.
- The file should be a clean, current-state document, not an ever-growing log. Superseded info gets replaced in place. The Session Log is the only append section, and it's capped (last 5–8 entries).
- **No-material-progress guard.** If the session produced no meaningful progress, decisions, or state changes, do **not** rebuild. Leave an existing file as-is (or, if new, write a minimal stub), add at most a one-line Session Log entry, and still emit the restart prompt. Never overwrite a rich file with a thin one.
- Keep the total file length manageable. If a section is getting long, condense — it needs to fit comfortably in a context window alongside other project files.

### Step 4: Save the File

First, detect the environment: **if a Bash/filesystem tool is available, you are in Claude Code** — use that branch. Otherwise Claude Chat. If uncertain, attempt the Code path and fall back on error.

Save the subproject file directly. **Do NOT ask for approval or review** (on an explicit invocation). Just save it.

- **In Claude Code:** Save to the resolved path from Step 1 (default `docs/handoffs/<slug>.md`, created if absent).
- **In Claude Chat:** Save to `/mnt/user-data/outputs/` and present it. Remind: "Replace the old version in your project knowledge with this one."
- **Collision guard:** if the target filename exists but its Status/Goal header is a *different* subproject, treat it as a collision — pick a more specific name, do not overwrite. This is the one case where no-approval yields.

### Step 5: Build Restart Prompt and Print It Inline (clipboard optional)

Construct a self-contained restart prompt:

```
Continue working on [project/subproject name].

Read [absolute path to the ginug file] in full — note Active Problems and Key
Decisions before acting — then pick up from Next Steps.

Context: [1-2 sentences on what we were doing and where we stopped]
Priority: [the single most important next action]
```

Rules for the restart prompt:
- Use absolute file paths
- Keep it as short as possible while keeping the labeled fields (~8 non-blank lines)
- Reference the actual file just saved, and point the next agent at Active Problems + Key Decisions so it doesn't re-walk known dead ends

**Always print the restart prompt inline in the chat, inside a fenced code block.** This is the durable record — it survives a cleared clipboard. Copying to the clipboard is a convenience on top, never a replacement.

- **In Claude Code:** Print inline, then *best-effort* copy to the system clipboard, trying these in order until one exists: `pbcopy` (macOS) → `wl-copy` (Linux/Wayland) → `xclip -selection clipboard` or `xsel --clipboard --input` (Linux/X11) → `clip.exe` (WSL/Windows). Verify by reading the clipboard back where the tool supports it (`pbpaste`, `wl-paste`, `xclip -o`). If none is available or verification fails, skip it silently — the inline print is authoritative. Do not retry or troubleshoot.
- **In Claude Chat:** Print inline; there's no clipboard.

### Step 6: Confirm Done

Print the restart prompt inline (Step 5), then a confirmation block. **Make the clipboard line conditional on whether the clipboard copy actually succeeded** (a clipboard tool existed and, where verifiable, read back the prompt).

If clipboard copy succeeded:

```
---
Ginug complete.

Subproject: [identity]
Saved: [path to ginug file]
Restart prompt: printed above + copied to clipboard

Next: type /clear, then Cmd+V (or copy the prompt above), then Enter.
---
```

If clipboard was unavailable or unverified:

```
---
Ginug complete.

Subproject: [identity]
Saved: [path to ginug file]
Restart prompt: printed above (clipboard unavailable — copy it manually)

Next: type /clear, then paste the prompt above, then Enter.
---
```

Never claim a copy that didn't happen. In Claude Chat, replace the "Next" line with "Start a new conversation and paste the restart prompt."

## Important Rules

1. **Never ask for approval on an explicit invocation.** Save the file, print the restart prompt inline (copy to clipboard if available), confirm done. (Ambient triggers are the exception — they offer, then run on confirmation.)

2. **Preservation-default, not append, not wipe.** Every ginug produces a complete, clean, current file. Carry forward unsuperseded facts; replace only what changed. Don't tack new notes onto a stale file, and don't drop old facts just because this session ignored them.

3. **Failed approaches are valuable.** Always capture what didn't work and why in Active Problems or Key Decisions. This prevents the next session from wasting time on the same dead ends.

4. **Be specific about file paths and state.** "The app is mostly working" is useless. "App runs at localhost:5173, photo upload works for single files, drag-and-drop fails silently — see handleDrop() in /src/App.jsx line 142" is useful.

5. **Next Steps should be immediately actionable.** A fresh Claude session reading this file should be able to start working within its first response, without needing to ask the user what to do.

6. **Don't include conversation-specific context that won't matter next time.** The user's jokes, tangential discussions, abandoned ideas — leave them out. This is a working document, not a transcript.

7. **One file per subproject, strictly.** If work spans multiple subprojects in one session, update each file separately (Step 0). Don't merge unrelated work into one file.

8. **Get the real date before writing** the Session Log / Last-updated line — run `date`, never infer it.
