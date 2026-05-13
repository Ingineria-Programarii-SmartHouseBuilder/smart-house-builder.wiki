# Claude Session Starter

Paste this at the beginning of every new Claude Code session.
Replace nothing — copy and send as-is.

---

## Paste This

```
Read these files before we start — they are my full project context:
- C:\Users\Alexutza\Documents\ObsidianVault\SmartHouseBuilder\00 - Meta\Tasks.md
- C:\Users\Alexutza\Documents\ObsidianVault\SmartHouseBuilder\05 - Context Log\context_log.md
- C:\Users\Alexutza\Documents\ObsidianVault\SmartHouseBuilder\02 - Stack & Architecture\Backend Stack.md
- C:\Users\Alexutza\Documents\FII\anul2\sem2\ingineria programarii\incercarileMelePeUX\proiectGit\smart-house-builder\CLAUDE.md

After reading, tell me:
1. What was the last thing we worked on
2. What is currently in progress
3. What is the recommended next step
```

---

## What each file gives Claude

| File | What it loads |
|---|---|
| `Tasks.md` | Completed work, in-progress items, full TODO list |
| `context_log.md` | Every implementation decision made so far, session by session |
| `Backend Stack.md` | Tech stack, all class links, dependencies |
| `CLAUDE.md` | Hard rules — git workflow, DB rules, code conventions (auto-loaded but good to confirm) |

---

## Optional adds (paste when relevant)

**If working on a specific class:**
```
Also read: C:\Users\Alexutza\Documents\ObsidianVault\SmartHouseBuilder\02 - Stack & Architecture\<ClassName>.md
```

**If you want Claude to document the session at the end:**
```
At the end of this session, update context_log.md, Tasks.md, and comethrough_log.json with what we did.
```

**If starting a new feature:**
```
We are starting a new feature branch. Branch name: feature/<name>. Base it off development.
```

---

## How to keep this file useful

- After every session, make sure `Tasks.md` and `context_log.md` were updated (Claude does this when asked)
- If the project changes significantly (new team member, new feature area, architecture change), add a note to `context_log.md` manually