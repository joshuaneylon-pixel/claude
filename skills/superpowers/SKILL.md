---
name: superpowers
description: Browse and install skills from the superpowers marketplace. Use when the user wants to install, list, or remove Claude Code skills/plugins. Trigger on commands like /superpowers, /plugin, /marketplace, or when users ask to add skills.
---

# Superpowers Marketplace

A marketplace for Claude Code skills. Helps users discover, install, and manage skills.

## Available Skills in the Marketplace

| Skill | Description | Install Command |
|-------|-------------|-----------------|
| `session-start-hook` | Creates SessionStart hooks to install deps on Claude Code web sessions | Built-in |
| `update-config` | Configure Claude Code settings and hooks via settings.json | Built-in |
| `simplify` | Reviews changed code for quality and efficiency, then fixes issues | Built-in |
| `loop` | Run a prompt or slash command on a recurring interval | Built-in |
| `schedule` | Create and manage scheduled remote agents on a cron schedule | Built-in |
| `claude-api` | Build apps with the Claude API or Anthropic SDK | Built-in |
| `keybindings-help` | Customize keyboard shortcuts and keybindings | Built-in |
| `superpowers` | This marketplace skill | Installed |

## How to Use This Skill

When the user invokes this skill:

1. **List skills**: Show the table of available marketplace skills above
2. **Install a skill**: If the user asks to install a skill, help them add it to `~/.claude/skills/`
3. **Check installed skills**: Run `ls ~/.claude/skills/` to show what's installed
4. **Get skill details**: Describe what a specific skill does and how to use it

## Installing a Custom Skill

To install a skill from a URL or local path:

```bash
# From a git repo
git clone <skill-repo-url> ~/.claude/skills/<skill-name>

# Or create manually
mkdir -p ~/.claude/skills/<skill-name>
# Then create a SKILL.md file in that directory
```

A valid skill requires a `SKILL.md` file with frontmatter:
```markdown
---
name: skill-name
description: When to trigger this skill and what it does.
---

# Skill content and instructions here
```

## Checking Installed Skills

```bash
ls ~/.claude/skills/
```

Each subdirectory in `~/.claude/skills/` is an installed skill.

## Usage

When this skill runs, always:
1. Show the user what skills are currently installed (`ls ~/.claude/skills/`)
2. Display the marketplace table of available skills
3. Ask if they want to install or learn more about any skill
4. Help them accomplish their goal
