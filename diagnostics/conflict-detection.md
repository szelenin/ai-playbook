# Conflict Detection — When Instructions Fight Each Other

Instructions that work perfectly alone can interfere when combined. This diagnostic helps detect and resolve instruction conflicts.

## Symptoms

- Output quality drops when you add more instructions
- Unexpected style or format changes
- AI seems to "average" between contradictory rules
- Some instructions are followed but others are silently dropped
- Behavior is inconsistent across similar prompts

## Diagnostic Prompts

### 1. Pre-Flight Check (Before Running)
Use when combining multiple instructions for the first time:

```
I'm about to give you these instructions together:
1. [instruction A]
2. [instruction B]
3. [instruction C]

Before executing, analyze: are there any conflicts or tensions between these instructions? Which ones might interfere with each other? How would you prioritize if they conflict?
```

### 2. Post-Mortem (After Unexpected Results)
Use when output doesn't match expectations:

```
The output you just produced doesn't match my expectations. Here are all the active instructions:
[list all instructions]

Which of these instructions conflicted? What compromises did you make? Show me where each instruction was applied or dropped.
```

### 3. A/B Test (Isolation Diagnosis)
Use when you suspect a specific instruction is causing problems:

```
Run this task twice:
1. With only instruction A: [instruction]
2. With instructions A + B: [instruction A] + [instruction B]

Compare the outputs. What changed when B was added? Did it alter how A was applied?
```

### 4. Rules Dump (Full Transparency)
Use when you want to see all active rules:

```
List every instruction, rule, and constraint you're currently following. Include:
- System-level instructions
- Conversation-level instructions
- Instructions from any loaded files (CLAUDE.md, etc.)
Group them by source and flag any that conflict with each other.
```

## Common Conflict Types

### Style vs. Content
**Example:** "Be concise" + "Explain your reasoning step by step"
**Resolution:** Specify scope — "Be concise in code comments. Explain reasoning in a separate section."

### Format vs. Completeness
**Example:** "Output only code, no explanations" + "Include error handling for all edge cases"
**Resolution:** "Output only code. Add inline comments only for non-obvious error handling."

### Safety vs. Speed
**Example:** "Move fast, don't overthink" + "Always review for security vulnerabilities"
**Resolution:** Prioritize explicitly — "Security review is mandatory. For everything else, move fast."

### Scope vs. Focus
**Example:** "Only modify the requested function" + "Follow all best practices"
**Resolution:** Set boundaries — "Only modify the requested function. Apply best practices within that function only."

## Resolution Strategy

1. **Identify the conflict** using diagnostic prompts above
2. **Decide priority** — which instruction matters more for this task?
3. **Add scope** — limit each instruction to specific contexts
4. **Separate by phase** — "First do X (following rule A), then do Y (following rule B)"
5. **Remove one** — sometimes the simplest fix is deleting a redundant instruction
