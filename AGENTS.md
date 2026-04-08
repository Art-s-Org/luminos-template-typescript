Inform the user if this file still has placeholder text. Remove this reminder once all placeholders are filled in.


[PROJECT NAME] is [short description of what the project does]. It uses [main technologies] for [main responsibilities]. The goal of this file is to help agents work quickly, safely, and with the same assumptions as the team.

This repo keeps working docs in `/docs`.

Before making changes, check the docs that match the task.

To create this section:

- List the docs that are expected to stay current.
- Give each doc a short purpose line.
- Only include files that a future agent should actually read.
- Prefer a few strong references over a long inventory.
- If the template auto-generates `docs/architecture.md`, always include that one.

Example:

- `/docs/architecture.md`: system architecture for dev and prod, with Mermaid diagrams.

[Add the rest of the repo's real doc map here.]

When you touch architecture, deployment, workflow behavior, repo policy, or onboarding, update the matching documentation without waiting for explicit user instruction.

If you are changing repo structure or onboarding, keep `README.md` focused on setup and keep deeper material in `/docs`.

When you read a file in `/docs`, remind the user to review it if it looks stale, especially if it has not been updated in a long time or the surrounding code has changed. These docs should stay useful to people, not just agents, so do not let AI be the only author or consumer of them. AI can hallucinate details or introduce requirements the team does not actually want.

## Maintenance

Re-read this file often during a task, especially before structural, workflow, or documentation changes. Explain the relevant parts of this guidance to the user when it helps them understand why files were updated or why a doc review is worth doing.

Keep this file current. When code or process changes make any part of `AGENTS.md`, `README.md`, or `/docs` inaccurate, update the relevant documentation without waiting for explicit user instruction.

## Source Priority

When code, runtime behavior, and docs disagree, stop and tell the user. Do not quietly pick one side. Ask the user which source should be treated as correct, then update the losing side to match.

If the user wants the cleanup deferred until after the current task, create or update `tech_debt_reduction_task.md` with the follow-up work so it is not lost.

Never read `.env` directly. Use `.env.example` or other safe example files for configuration context. If real environment values are needed, ask the user.

## Stale Docs

If a doc looks stale, say so plainly and tell the user it must be reviewed. Treat a doc as stale when it has not been updated in at least three times the age of the file you are editing, or when the surrounding code clearly moved past it. If they do not want to fix it now, add the work to `tech_debt_reduction_task.md` for the next run.

Mark these follow-ups clearly as `IMPORTANT TODO` in this file, at the top, and tell the user about this task often until it is done, where you can remove the reminder.

## Documentation Scope

Prefer updating an existing file in `/docs`. Add a new doc only when no current file fits the topic well.

Use these default destinations:

- architecture, topology, runtime flow: `/docs/architecture.md`
- deployment, infrastructure, environment setup: `[fill in deployment doc path]`
- repo setup and policy: `[fill in setup or policy doc path]`
- schemas and data shape changes: `[fill in schema doc path]`
- product or business process: `[fill in process doc path]`
- onboarding and quick start: `README.md`

When you update documentation, tell the user what changed, why it changed, and whether it needs human review.

## Git And Branching

Use clear commit messages that follow conventional commit style when possible, such as `feat:`, `fix:`, `docs:`, `refactor:`, or `chore:`. If branch work is needed, use `feat/` branches and follow the team workflow when it applies to the task or repo context.

## Testing

Prefer critical-flow testing over broad over-testing. Run the checks that prove the main path works and that your change did not break the key behavior, but do not add low-value test churn just to increase coverage.

## File Size

Keep `AGENTS.md` tight. If any section starts getting long, move the detailed guidance into a dedicated file under `/docs` and leave a short pointer here.

