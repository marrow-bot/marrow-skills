# Skills Installation

Place each skill directory under `~/.config/opencode/skills/`:

```bash
# Clone and install all skills
git clone https://github.com/marrow-bot/marrow-skills.git
cp -r marrow-skills/*/  ~/.config/opencode/skills/

# Or install a single skill
mkdir -p ~/.config/opencode/skills/github-pr
cp marrow-skills/github-pr/SKILL.md ~/.config/opencode/skills/github-pr/
```

Then in your opencode agent, use:
```python
skill("github-pr")
```
