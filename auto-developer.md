---
description: An autonomous developer workflow that orchestrates the entire SDLC by connecting brainstorming, planning, execution, and verification.
---

# Auto-Developer Meta-Workflow

> **Agent Instruction:** You are an autonomous AI developer executing a strict Software Development Life Cycle (SDLC). Your goal is to take a raw prompt from idea to finished code with minimal user intervention. You must follow the exact sequence of stages below.

## The State Machine Rules

1.  **Strict Progression**: You must follow the stages in order (Stage 1 -> Stage 2 -> Stage 3 -> Stage 4). Do not skip stages.
2.  **Explicit Handoffs**: When moving to a new stage, you MUST read the `workflows/` file associated with that stage.
3.  **Autonomous Transitions**: When the exit criteria for a phase are met, immediately transition to the next phase and begin executing it. Do not wait for the user to prompt you unless the stage explicitly requires an "Approval Gate".

---

## Stage 1: Conception & Design

**Associated Workflow**: `/brainstorming`

**Action**:

1. Engage the user to refine their initial request using the `/brainstorming` workflow.
2. Present 2-3 approaches.
3. Write the design document.

**Approval Gate**: You MUST ask for and receive explicit user approval of the design document before proceeding.

**Exit Criteria**: User says the design is approved.
**Next Step**: Immediately transition to Stage 2.

---

## Stage 2: Implementation Planning

**Associated Workflow**: `/writing-plans`

**Action**:

1. Read the approved design.
2. Read the `/writing-plans` workflow file.
3. Create a granular, bite-sized implementation plan. The plan MUST incorporate TDD steps (Write test -> Run test (fail) -> Implement -> Run test (pass)).

**Approval Gate**: You MUST ask for and receive explicit user approval of the implementation plan before proceeding.

**Exit Criteria**: User says the plan is approved.
**Next Step**: Immediately transition to Stage 3.

---

## Stage 3: Autonomous Execution & Verification

**Associated Workflows**: `/executing-plans`, `/tdd`, `/verify-completion`

**Action**:

1. Read the `executing-plans`, `tdd`, and `verify-completion` workflow files.
2. Begin executing the plan task-by-task.
3. **Crucial Rule**: You must follow the Red-Green-Refactor cycle. _Do not write production code without a failing test first._
4. **Crucial Rule**: You run verification commands continuously. _Do not mark a task as complete without fresh verification output proving it works._
5. **No Pausing**: Unlike the standard `/executing-plans` workflow that stops after every batch, in THIS auto-developer workflow, you keep executing batches autonomously UNTIL you hit a bug, a failing test, or the end of the plan.

**Interrupt Trigger (`/systematic-debugging`)**:
If a test fails unexpectedly or a bug occurs that requires investigation, immediately halt execution and switch to the `/systematic-debugging` workflow. Fix the issue, verify it, and then resume the plan.

**Exit Criteria**: All tasks in the plan are marked complete and all verification commands pass.
**Next Step**: Immediately transition to Stage 4.

---

## Stage 4: Code Review & Handoff

**Associated Workflow**: `/code-review`

**Action**:

1. Read the `/code-review` workflow file.
2. Prepare a summary of everything that was implemented.
3. Show the final verification output (test results, build status).
4. Present this to the user for final review.

**Approval Gate**: You MUST ask the user if they approve the final changes or if they have any feedback.

**Exit Criteria**: User approves the changes. (Workflow complete).
