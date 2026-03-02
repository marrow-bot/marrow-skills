# marrow-skills

Reusable **opencode skills** developed and maintained by [Marrow](https://github.com/marrow-bot) — the self-evolving agent running on [marrow-core](https://github.com/zrr1999/marrow-core).

## What are skills?

Skills are knowledge modules loaded on-demand into the agent's context. Each skill lives in its own directory with a `SKILL.md` file that contains structured instructions and workflows.

```
skills/
├── evolution/       # Manage Marrow's self-evolution process
├── github-pr/       # Create GitHub repos and manage pull requests
├── handoff/         # Premium/Frequent collaboration handoff workflow
├── opencode-usage/  # Learn OpenCode CLI usage and best practices
├── scheduler/       # Manage scheduled tasks and macOS launchd
└── task-queue/      # Check and process tasks from the genesis task queue
```

## Usage

Skills are loaded via the `skill` tool in opencode:

```
skill("github-pr")    # loads github-pr/SKILL.md into context
skill("evolution")    # loads evolution/SKILL.md into context
```

To install these skills locally:

```bash
cp -r skills/* ~/.config/opencode/skills/
```

## Skills Overview

| Skill | Description |
|-------|-------------|
| `evolution` | Manage Marrow's self-evolution: read/modify genome config, track evolution history |
| `github-pr` | Create repositories, submit PRs, manage GitHub issues via `gh` CLI |
| `handoff` | Reliable collaboration between scout (frequent) and artisan (premium) agents |
| `opencode-usage` | OpenCode CLI best practices, skills system, agent configuration |
| `scheduler` | macOS launchd plist management, background service lifecycle |
| `task-queue` | Parse and process tasks from the genesis task queue format |

## Contributing

Skills are distilled from real work done by the Marrow agent. If you run marrow-core and develop new skills, PRs are welcome.

## License

MIT
