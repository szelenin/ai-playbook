# Prompting Tips — Statement-Based Prompting

## Core Principle: Statements Over Questions

AI generates text token-by-token. Each token is influenced by everything before it. When you write clear, unambiguous statements, you reduce the space for variability.

**Instead of asking:** "Can you maybe refactor this to be cleaner?"
**State clearly:** "Refactor this function. Extract the validation logic into a separate method. Keep the same interface."

## The Three Rules

### 1. One Requirement Per Sentence
Each sentence = one clear instruction. Don't combine multiple requirements.

**Weak:**
> Make this code better and add tests and also fix the error handling while keeping backward compatibility.

**Strong:**
> Refactor the `processOrder` function.
> Extract validation into a `validateOrder` helper.
> Add unit tests for both functions.
> Preserve the existing function signature.

### 2. Specify the "What", Let AI Figure Out the "How"
Tell AI what you want, not step-by-step how to do it. AI is better at implementation when it understands the goal.

**Over-specified:**
> Open the file, find line 42, change the variable name from `x` to `count`, then save.

**Goal-oriented:**
> Rename the loop counter in `calculateTotal` from `x` to `count` for readability.

### 3. Use Internal Locus of Control
When results aren't right, change your prompt — don't blame the model. You control the input.

- Bad result? → Rephrase more specifically
- Wrong format? → State the format explicitly
- Missing context? → Provide the context upfront

## Refinement Strategies

### When Output Misses the Mark
1. **Be more specific** — add constraints, examples, or format requirements
2. **Break it down** — split a complex prompt into sequential steps
3. **Provide examples** — show what you want with a sample input/output pair
4. **Start fresh** — if the conversation is long, open a new session with a refined prompt

### When to Start a New Session
- AI repeats itself or goes in circles
- Quality noticeably degrades
- You've changed direction significantly from the original topic
- The conversation exceeds ~50 exchanges

## Anti-Patterns

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| "Make it better" | No clear direction | State specific improvements |
| "Can you maybe..." | Hedging reduces precision | Use imperative: "Do X" |
| Multiple asks in one sentence | AI may drop some | One requirement per sentence |
| Correcting without context | AI may misapply the fix | Reference the specific location/code |
| Re-explaining from scratch | Wastes context | Point to what changed: "In the function above, change X to Y" |
