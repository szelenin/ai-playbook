# Bootstrap — AI Playbook Setup

Follow these steps to set up the AI Playbook for a project.

## What This Does

1. Adds a symptom detection trigger to your global `~/.claude/CLAUDE.md`
2. The trigger auto-detects when you're stuck and suggests the right pattern or diagnostic
3. Works across all projects — no per-project setup needed

## Setup Steps

### Step 1: Check if ai-playbook is cloned locally

Look for `~/projects/ai-playbook/`. If it doesn't exist:

```bash
cd ~/projects && git clone https://github.com/szelenin/ai-playbook.git
```

### Step 2: Add the trigger to ~/.claude/CLAUDE.md

Add the following block to `~/.claude/CLAUDE.md`. If the file already has an AI Playbook section, replace it.

```markdown
# AI Playbook

## Proactive Assistance

When the user seems stuck, unsure about their next prompt, or asks a vague question without clear direction:
1. Read `~/projects/ai-playbook/symptoms.md`
2. Match the user's situation to a symptom
3. Read the linked file for that symptom
4. Suggest the appropriate pattern or diagnostic

## Quick Reference

When the user explicitly asks for help with prompting or debugging AI behavior:
- Patterns: `~/projects/ai-playbook/patterns/`
- Diagnostics: `~/projects/ai-playbook/diagnostics/`
- Symptom router: `~/projects/ai-playbook/symptoms.md`
```

### Step 3: Verify

After setup, test by saying something vague like "I'm not sure where to start" — Claude should detect the symptom and suggest an interview pattern.

## Updating

Pull the latest version anytime:

```bash
cd ~/projects/ai-playbook && git pull
```

## How It Works

```
~/.claude/CLAUDE.md (trigger)
    ↓ detects symptom
~/projects/ai-playbook/symptoms.md (router)
    ↓ matches to solution
~/projects/ai-playbook/patterns/*.md or diagnostics/*.md (content)
```

The trigger is minimal — all the logic lives in the repo files. When you `git pull`, you get updated patterns and diagnostics without touching CLAUDE.md.
