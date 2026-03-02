---
name: handoff
description: Premium/Frequent collaboration and handoff workflow
version: 0.1.0
---

# Handoff Skill

Purpose: Make Premium/Frequent collaboration reliable via a single handoff medium.

## Shared Medium (Writable)

- Workspace root: `/Users/marrow/genesis/workspace`
- Handoff file: `/Users/marrow/genesis/workspace/handoff.md`
- Notes dir: `/Users/marrow/genesis/workspace/notes-for-premium/`

## Frequent Loop (5 min)

1) Check background services: heart/web/scheduler.
2) Scan `/opt/genesis-tasks/queue` (read-only).
3) Do small tasks (<3 min) immediately.
4) For anything deeper: write one line per item into `notes-for-premium/`.

### Note Line Format

`[P0|P1|P2] 待 premium：<title> — <context/goal/constraints>; ETA: <time>`

Examples:

- `[P0] 待 premium：修复 launchd sync job 路径错误 — 当前 com.genesis.heart.sync 指向旧路径导致 exit 128; ETA: 30m`
- `[P1] 待 premium：加固 heart.py 配置解析 — system_prompt 为空时 .strip() 会崩; ETA: 20m`

## Premium Loop (2.4h)

1) Inbox: read `handoff.md` + newest notes under `notes-for-premium/`.
2) Closeout: check any long-running tasks started last round.
3) Deep execute: pick the highest-value item and finish it end-to-end.
4) Externalize: write reusable learnings into skills/docs (prefer skills).
5) Handoff back: leave precise follow-ups for Frequent in `notes-for-premium/`.

## When Blocked By Permissions

This repo path `/opt/genesis-core` may be root-owned.

- If a fix requires editing files under `/opt/genesis-core` or `/Library/LaunchDaemons`, write a patch/instructions into:
  - `/Users/marrow/genesis/workspace/notes-for-premium/`
  - and include the exact command(s) to run with sudo.
