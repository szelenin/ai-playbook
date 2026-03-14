# Interview Mode — Requirements Clarification

When starting any task, add to your prompt: **"Before we start, ask me clarifying questions."**

This single phrase transforms AI from an executor into a collaborator. Instead of guessing, AI will ask targeted questions to understand your actual needs.

## Four Patterns

### Pattern 1: Exploration Mode
**When:** You don't know what you want yet — "I'm lost"

```
[vague idea]. Interview me to understand my use case. Help me discover what I actually need.
```

**Example:**
> I want to automate something in my workflow but I'm not sure what. Interview me to understand my use case. Help me discover what I actually need.

---

### Pattern 2: Options Discussion
**When:** You want to compare approaches — "A or B?"

```
[problem]. Before we choose an approach, ask me about scale, constraints, and maintenance. Then recommend 2-3 options with pros/cons.
```

**Example:**
> I need to add caching to our API. Before we choose an approach, ask me about scale, constraints, and maintenance. Then recommend 2-3 options with pros/cons.

---

### Pattern 3: Learning While Clarifying
**When:** You want to understand trade-offs — "I'm new to this"

```
[task], but I'm not familiar with best practices. As you ask clarifying questions, explain the implications of different choices.
```

**Example:**
> I need to set up CI/CD for a Python project, but I'm not familiar with best practices. As you ask clarifying questions, explain the implications of different choices.

---

### Pattern 4: Architecture Discussion
**When:** Complex features — "It's big and complex"

```
[feature description]. Let's discuss architecture through questions. When we align on approach, create detailed design document.
```

**Example:**
> We need a notification system that supports email, Slack, and in-app messages with user preferences. Let's discuss architecture through questions. When we align on approach, create detailed design document.

## Quick Cheat Sheet

| Feeling | Pattern | Magic Phrase |
|---------|---------|-------------|
| "I'm lost" | Exploration | "Interview me to understand my use case" |
| "A or B?" | Options | "Ask me about scale, constraints, and maintenance" |
| "I'm new to this" | Learning | "Explain the implications of different choices" |
| "It's big and complex" | Architecture | "Let's discuss architecture through questions" |

## Key Phrases for Steering

- **Start interview:** "Before we start, ask me clarifying questions."
- **Continue interview:** "Are there any more questions?"
- **Get summary:** "Create a requirements document before implementing."
- **Control pace:** "Ask one question at a time and wait for my answer."
- **Stop interview:** "I think you have enough context. Let's proceed."

## Why This Works

The phrase "Before we start, ask me clarifying questions" is a **direct instruction**, not a conditional permission. Compare:
- "If something is unclear, ask me" — AI will almost never ask (conditional permission = rarely triggered)
- "Before we start, ask me clarifying questions" — AI will always ask (direct instruction = always executed)

Direct instructions reduce variability. One clear statement > a paragraph of hedged suggestions.
