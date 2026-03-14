# Context Pollution — When the Canvas Gets Dirty

AI quality degrades over long conversations. This isn't a bug — it's how token-by-token generation works. Every previous message influences the next output. Over time, noise accumulates.

## Symptoms

- AI repeats itself or loops on the same idea
- Contradicts something it said earlier
- Loses track of decisions made earlier in the conversation
- Output quality is noticeably lower than at the start
- AI seems to "forget" constraints or requirements
- Responses get longer and less focused

## Why This Happens

The **canvas of narrative** — everything in the conversation — shapes each new token. As the conversation grows:
- Important decisions get buried under newer messages
- Conflicting suggestions from different parts of the conversation create ambiguity
- The model "averages" across all context rather than focusing on the latest state
- Earlier mistakes or rejected approaches still influence generation

## When to Start Fresh

### Definitely start fresh when:
- AI repeats the same wrong approach after 2+ corrections
- You've changed direction significantly from the original topic
- The conversation exceeds ~50 exchanges
- You notice the same information being explained multiple times

### Don't start fresh when:
- You're in the middle of a multi-step task with accumulated context
- The conversation is under 20 exchanges and still coherent
- You can fix the issue by being more specific in your next prompt

## Context Management Strategies

### 1. Summarize and Reset
When starting a new session after a long conversation:

```
Here's where we left off:
- Decision 1: [what was decided]
- Decision 2: [what was decided]
- Current state: [what's done, what's remaining]
- Key constraint: [the most important rule]

Continue from here.
```

### 2. Pin Important Decisions
Repeat key decisions periodically to keep them "fresh" in context:

```
Reminder of our constraints before continuing:
- We're using PostgreSQL, not MongoDB
- The API must be backward compatible
- All responses must be under 200ms
```

### 3. Use External Memory
Don't rely on conversation memory for important state:
- Keep a `TODO.md` or `PROJECT_SPEC.md` with current decisions
- Reference files instead of repeating context: "See the spec in PROJECT_SPEC.md"
- Use version control to track what changed and why

### 4. Scope Each Message
Keep individual messages focused on one topic:
- One task per message
- Clear start and end for each subtask
- Don't mix unrelated concerns in the same exchange

## Prevention

- **Baby steps:** Break work into small, self-contained exchanges
- **Commit often:** Save progress to files/git so you can start fresh without losing work
- **Name things:** Reference specific files, functions, and line numbers instead of "the code above"
- **Externalize state:** Move decisions out of the conversation into documents
