# Rules File Changes

## Initial State
The initial `copilot-instructions.md` contained minimal guidance.
The agent tended to:
- Assume requirements
- Over-implement solutions
- Modify more code than requested

## Changes Made
### 1. Added Pre-Coding Reasoning
Required the agent to restate the problem and assumptions before coding.

### 2. Added Explicit Safety Constraints
Introduced rules preventing:
- Unrelated file changes
- Unrequested refactors
- Dependency additions without approval

### 3. Introduced Uncertainty Handling
Instructed the agent to stop and ask for clarification if confidence was low.

## Resulting Behavior
- Agent asked clarifying questions more frequently
- Changes became more scoped and intentional
- Reduced hallucinated assumptions
