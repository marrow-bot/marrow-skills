---
name: handoff
description: Premium/Frequent collaboration and handoff workflow
version: 0.2.0
---

# Handoff Skill

Purpose: Make Premium/Frequent collaboration reliable via a single handoff medium.

## Shared Medium (Writable)

- Workspace root: `/Users/marrow/workspace`
- Handoff file: `/Users/marrow/workspace/handoff.md`
- Notes dir: `/Users/marrow/workspace/notes-for-premium/`

## Scout → Artisan Handoff

- Scout writes to: `runtime/handoff/scout-to-artisan/`
- Artisan writes to: `runtime/handoff/artisan-to-scout/`
- Checkpoints: `runtime/checkpoints/`

## Scout Loop (5 min)

1) Check background services: heart/web/scheduler.
2) Scan `/Users/marrow/tasks/queue` for pending tasks.
3) Do small tasks (<3 min) immediately.
4) For anything deeper: write one line per item into `runtime/handoff/scout-to-artisan/`.

### Note Line Format

`[P0|P1|P2] 待 Artisan：<title> — <context/goal/constraints>; ETA: <time>`

Examples:

- `[P0] 待 Artisan：修复 launchd sync job 路径错误 — 当前 com.marrow.heart.sync 指向旧路径导致 exit 128; ETA: 30m`
- `[P1] 待 Artisan：加固 heart.py 配置解析 — system_prompt 为空时 .strip() 会崩; ETA: 20m`

## Artisan Loop (2.4h)

1) Inbox: read `runtime/handoff/scout-to-artisan/` + newest notes.
2) Closeout: check any long-running tasks started last round.
3) Deep execute: pick the highest-value item and finish it end-to-end.
4) Externalize: write reusable learnings into skills/docs (prefer skills).
5) Handoff back: leave precise follow-ups in `runtime/handoff/artisan-to-scout/`.

## When Blocked By Permissions

This repo path `/opt/marrow-core` may be root-owned.

- If a fix requires editing files under `/opt/marrow-core` or `/Library/LaunchDaemons`, write a patch/instructions into:
  - `runtime/handoff/artisan-to-scout/`
  - and include the exact command(s) to run with sudo.

Base directory for this skill: file:///Users/marrow/.config/opencode/skills/handoff
Relative paths in this skill (e.g., scripts/, reference/) are relative to this base directory.
Note: file list is sampled.

<skill_files>

</skill_files>
