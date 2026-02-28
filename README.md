# Autonomous Agent Workflows

Welcome to the `agents/workflows` directory. This collection of workflows defines the standard operating procedures and "meta-skills" for autonomous AI development.

These workflows are designed to be ingested by an AI coding assistant (like the Auto-Developer) to establish a rigorous, professional Software Development Life Cycle (SDLC). By strictly defining how an agent should brainstorm, plan, execute, and verify code, these workflows elevate AI output from simple code generation to reliable, engineering-grade software development.

> **Note:** Many of these workflows are adapted and inspired by the excellent [obra/superpowers](https://github.com/obra/superpowers) repository, which pioneered the concept of providing AI agents with explicit "skills."

## 🚀 The Auto-Developer Meta-Workflow

The crown jewel of this directory is the **[`/auto-developer`](auto-developer.md)** meta-workflow.

Rather than running workflows in isolation, `/auto-developer` acts as an orchestrator. It acts as a state machine that guides the AI agent through the entire SDLC with minimal user intervention:

1. **Stage 1: Conception & Design** (calls `/brainstorming`)
2. **Stage 2: Implementation Planning** (calls `/writing-plans`)
3. **Stage 3: Autonomous Execution & Verification** (calls `/executing-plans`, `/tdd`, `/verify-completion`, and optionally `/systematic-debugging`)
4. **Stage 4: Code Review & Handoff** (calls `/code-review`)

## 📚 Available Workflows

You can invoke any of these workflows individually, or let the `/auto-developer` orchestrate them for you.

| Workflow Command            | File                                                 | Description                                                                                                                       |
| :-------------------------- | :--------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| **`/auto-developer`**       | [`auto-developer.md`](auto-developer.md)             | **Orchestrator:** Executes a strict SDLC from idea to finished code with minimal user intervention.                               |
| **`/brainstorming`**        | [`brainstorming.md`](brainstorming.md)               | **Design-First:** Collaborative brainstorming to refine ideas into approved specs _before_ writing any code.                      |
| **`/writing-plans`**        | [`writing-plans.md`](writing-plans.md)               | **Planning:** Write detailed, bite-sized implementation task lists assuming zero prior context.                                   |
| **`/executing-plans`**      | [`executing-plans.md`](executing-plans.md)           | **Execution:** Execute an implementation plan task-by-task in batches, with review checkpoints.                                   |
| **`/tdd`**                  | [`tdd.md`](tdd.md)                                   | **Discipline:** Test-Driven Development. Write the failing test first, then minimal code, then refactor. No exceptions.           |
| **`/verify-completion`**    | [`verify-completion.md`](verify-completion.md)       | **Verification:** Evidence-before-claims verification. Never claim success without running and reading fresh verification output. |
| **`/systematic-debugging`** | [`systematic-debugging.md`](systematic-debugging.md) | **Investigation:** 4-phase root cause debugging. Investigate before fixing; never guess-and-check.                                |
| **`/code-review`**          | [`code-review.md`](code-review.md)                   | **Quality Assurance:** Request and act on code review. Mandatory after major features or before merges.                           |

## 🛠️ Getting Started

### Using on a New Computer
If you are setting up on a new machine:
1. **Clone the repository**: `git clone https://github.com/sireiw/agent-workflows.git`
2. **Open in your IDE**: Ensure the folder is part of your active workspace.
3. **Reference the workflows**: Use the `@[filename]` syntax as usual.

### Pointing the Agent to a Different Directory
If you move this folder to a different location (e.g., `~/Documents/my-workflows`):
- **Explicit Instruction**: Tell the agent: *"My workflows are located in [path]. Please use them for this task."*
- **Workspace Context**: Simply add the folder to your VS Code/Cursor workspace, and the agent will discover them automatically.
- **Absolute Paths**: You can always reference a workflow via its full path: `@[/absolute/path/to/auto-developer.md]`.

## 🛠️ How to Use

To use these workflows with your AI agent:

1. **@ Mentioning:** Simply mention the specific workflow file in your prompt (e.g., `@[/auto-developer] Let's build a new CLI tool`).
2. **Slash Commands:** If your IDE or agent supports it, use the slash command shortcut (e.g., `/brainstorming I have an idea for a database schema`).

The AI agent will read the designated markdown file and instantly adopt the constraints, checklists, and behaviors defined within.

---

_For contributions and modifications, please ensure any new rules are deterministic, actionable (not abstract), and emphasize verification over assumptions._
