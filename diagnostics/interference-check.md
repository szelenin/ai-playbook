# Interference Check — When Instructions Silently Break Each Other

Unlike conflicts (where two rules openly contradict), interference is subtle. Instructions seem compatible but produce unexpected combined effects. The output is wrong, but you can't immediately see why.

## Symptoms

- Some rules are followed but others are silently dropped
- AI produces unexpected compromises nobody asked for
- Output works differently depending on instruction order
- Adding a seemingly harmless instruction changes unrelated behavior
- Behavior is inconsistent — sometimes it follows rule A, sometimes rule B

## The Four Types of Instructions

Understanding these types helps predict interference:

### 1. Scenario Instructions
Define when and where to act.
> "When the user asks about deployment, suggest Docker."

### 2. Mode-Switching Instructions
Change AI behavior for a duration.
> "From now on, respond as a senior code reviewer."

### 3. Creation Instructions
Define what to produce.
> "Generate a REST API with CRUD endpoints."

### 4. Decorator Instructions
Add constraints to any output.
> "Always include error handling." / "Keep responses under 100 words."

**Interference risk is highest** between mode-switching and decorator instructions, because both modify the same output in different ways.

## Diagnostic Process

### Step 1: Isolate
Run each instruction alone and save the output:

```
Ignore all other instructions. Only follow this one:
[instruction A]

Now apply it to: [your task]
```

Repeat for each instruction.

### Step 2: Compare
Run all instructions together:

```
Follow all of these instructions:
[instruction A]
[instruction B]
[instruction C]

Apply them to: [your task]
```

### Step 3: Identify the Interference
Compare the combined output to each isolated output:

```
I ran these instructions individually and together. Here are the results:
- A alone: [output]
- B alone: [output]
- A+B together: [output]

What changed? Which instruction was weakened or dropped when combined?
```

### Step 4: Fix
Common fixes for interference:

**Explicit priority:**
```
Priority order (highest first):
1. Security rules — never compromise
2. Format rules — follow exactly
3. Style rules — follow when possible
```

**Scope separation:**
```
For code output: follow instructions A and B.
For explanations: follow instructions C and D.
Never mix these scopes.
```

**Sequential application:**
```
First, generate the code following instruction A.
Then, review and modify it following instruction B.
Show both versions.
```

## Quick Interference Test

When adding a new instruction to an existing set:

```
I'm adding this new instruction to my existing set:
NEW: [new instruction]
EXISTING: [list existing instructions]

Will the new instruction interfere with any existing ones? If so, how should I phrase it to avoid interference?
```

## Prevention Checklist

- [ ] Each instruction has a clear, non-overlapping scope
- [ ] Decorator instructions don't contradict mode-switching instructions
- [ ] Priority is explicitly stated when instructions could compete
- [ ] Instructions are tested in combination, not just individually
- [ ] No instruction implicitly negates another
