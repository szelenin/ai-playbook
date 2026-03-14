# AI Playbook

Personal library of AI workflow patterns, diagnostic tools, and prompting strategies. Designed to work with Claude Code and other AI assistants.

## What's Inside

- **patterns/** — Reusable prompting patterns for common situations (exploration, architecture, options comparison)
- **diagnostics/** — Tools for debugging AI behavior (instruction conflicts, context pollution, interference)
- **bootstrap/** — Setup instructions for initializing new projects with this playbook
- **symptoms.md** — Central router that maps problems to solutions

## Quick Start

### Bootstrap a new project

In any Claude Code session:

```
Read https://raw.githubusercontent.com/szelenin/ai-playbook/main/bootstrap/setup.md and follow the setup instructions.
```

This will configure your local environment to use the playbook automatically.

### Manual usage

Reference any file directly:

```
Read ~/projects/ai-playbook/patterns/interview-mode.md and suggest the right pattern for my situation.
```

```
Read ~/projects/ai-playbook/diagnostics/conflict-detection.md and diagnose my current issue.
```

### Update

Pull latest version:

```bash
cd ~/projects/ai-playbook && git pull
```

## How It Works

1. `~/.claude/CLAUDE.md` contains a minimal trigger that detects when you're stuck
2. The trigger points to `symptoms.md` — a router that maps symptoms to solution files
3. Claude reads the matched file and suggests the appropriate pattern or diagnostic
4. Works proactively (auto-detection) and explicitly (you ask directly)

## Structure

```
ai-playbook/
├── README.md
├── symptoms.md              # Router: symptom → solution file
├── patterns/
│   ├── interview-mode.md    # Four interview patterns + magic phrases
│   └── prompting-tips.md    # Statement-based prompting, refinement strategies
├── diagnostics/
│   ├── conflict-detection.md    # Detect and resolve instruction conflicts
│   ├── context-pollution.md     # When to start fresh, canvas management
│   └── interference-check.md   # Instruction interference symptoms and fixes
└── bootstrap/
    └── setup.md             # Bootstrap instructions for new projects
```
