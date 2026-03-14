# Symptom Router

When detecting any of these symptoms, read the linked file and follow its guidance.

## User seems lost or unsure what to prompt
**Signals:** vague question, "I don't know where to start", hesitation, no clear direction
→ Read `patterns/interview-mode.md`. Help the user pick the right pattern and formulate their prompt.

## Output is inconsistent or doesn't match expectations
**Signals:** user says "that's not what I meant", rephrasing the same request, frustration with results
→ Read `patterns/prompting-tips.md`. Suggest statement-based refinement or a fresh start.

## Output quality degraded during conversation
**Signals:** AI repeating itself, losing track of earlier decisions, contradicting previous output, conversation is very long
→ Read `diagnostics/context-pollution.md`. Suggest context management strategies.

## AI seems to ignore parts of instructions
**Signals:** some rules followed but others silently dropped, unexpected compromises in output, inconsistent behavior on same prompt
→ Read `diagnostics/interference-check.md`. Run interference diagnosis.

## Multiple instructions producing conflicts
**Signals:** output quality drops when adding more instructions, unexpected style/format changes, model averaging between contradictory rules
→ Read `diagnostics/conflict-detection.md`. Run conflict diagnosis and resolution.

## Starting a new project
**Signals:** user mentions new project, empty workspace, fresh start
→ Read `bootstrap/setup.md`. Offer to set up the playbook for this project.
