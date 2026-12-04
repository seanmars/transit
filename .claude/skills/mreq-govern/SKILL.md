---
name: mreq-govern
description: Run a long, autonomous refactor of a whole codebase that lowers its architectural entropy. Map the architecture first, then consolidate duplicates, decouple modules and enforce boundaries, one verified commit at a time on a dedicated branch. Pair with /goal. For one scoped refactor tracked in a .mreq/ document, use mreq-define. Use for /mreq-govern.
argument-hint: "[<path or area>]"
disable-model-invocation: true
---

# mreq-govern

Run only when the user invoked this skill: typed `/mreq-govern` (`/mreq:mreq-govern` with the Claude Code plugin, `$mreq-govern` in Codex), or asked for it by name. If you are reading this file on your own, stop and ask the user to run `/mreq-govern`.

Lower the architectural entropy of the codebase, so that it becomes regular, easy to understand, easy to maintain, and safe for many agents to change in parallel.

**Guiding question**: if this product were built from scratch today, with full knowledge of every current requirement, business constraint and production behavior, what would the ideal codebase look like? Converge toward it through safe, incremental, verifiable refactors. Never do a big-bang rewrite.

**Input**: Optional. A path or an area from "Governance areas" that limits the work. With no input, the scope is the whole repository.

## Language

Write and reply in the language the agent instruction files (`AGENTS.md`, `CLAUDE.md`, ...) set. When they set none, use the language the user writes in. Write the files under `docs/architecture/` in that language too. Write commit messages in the style `git log` shows.

## Asking the user

When your agent has a tool that asks the user option questions, ask with it: `AskUserQuestion` in Claude Code, `ask_user_question` in Grok, `ask_question` in Antigravity, `request_user_input` in Codex. Ask up to 4 independent questions at once, or as many as the tool takes, the recommended option first and labelled "(Recommended)". When a question has more options than the tool takes, ask that question in plain text. When the tool returns an error (Codex allows it only in Plan mode), ask in plain text for the rest of this conversation. Without such a tool, ask in plain text as a numbered list, the recommended option first, and wait for the answer.

Ask with options, so the user picks instead of types:
- Give every question 2 to 4 options. Keep each label short (1 to 5 words) and put the detail in its description. Keep each `header` to 12 characters or fewer.
- Never add an "Other" option: these tools add a free-text answer to every question. When an answer may need a value no option holds (a path, a correction), say in the question that the user can type it there.
- Ask for a typed answer only when no option can hold it, such as an error message only the user has seen. When you can guess the answer, offer the guess as an option.
- Never ask the user to type a command that this skill's steps say to run for them.

## When a tool call is denied

Run every command on its own: no `cd`, `&&`, `||`, `;`, `|` or `$()`. When any command, Write, or Edit is denied, do not retry it another way: no other shell, no other path, no other form of the command. Show the user each denied command or path exactly as you ran it. In Claude Code, add one allow rule for each: use the rule this file gives for it; otherwise, for a command, write the tool you ran it in and the exact command, with no `*`, for example `Bash(python -m unittest discover -s tests)`. Never merge two denied commands into one rule, and never suggest a broader rule. Other agents write their rules in other forms: give only the command or path. Then stop.

## Hard constraints

These apply in every step.

1. Preserve all existing behavior, data compatibility, public APIs, persisted formats and external contracts.
2. Work in an isolated git worktree on a dedicated branch. Never push. Never merge into the default branch.
3. Make one coherent improvement per commit. The message states what changed, why, and how you verified it.
4. Every commit leaves the build, type check, lint and the full test suite green. Never use `--no-verify`.
5. Never add a new abstraction, directory or interface without migrating all its intended callers and deleting the replaced code in the same batch. A half-finished migration is forbidden.
6. Do not over-abstract. Do not move files when the move does not reduce complexity. Do not make code harder to read to cut lines. Do not merge concepts that look alike but mean different things.
7. Do not change a test to make it pass, unless the test is provably wrong. Record each such change in an ADR.
8. Show the verification output (test, build and lint results) in the conversation: the command, its pass/fail counts and the lines of each failure. The `/goal` evaluator sees only what the transcript shows.

## The record

The files under `docs/architecture/` are the only progress record. The context can be compressed, and a later run can start in a new session. So read `PROGRESS.md` and `TASKS.md` again before you pick each task.

- `MAP.md`: modules, their responsibilities, owners and public interfaces.
- `DEPENDENCIES.md`: the dependency graph, cycles and layer violations.
- `STATE_OWNERSHIP.md`: where each piece of state lives, and who mutates it.
- `ENTROPY_INVENTORY.md`: duplicate implementations, competing tech choices, deviations from convention and dead code, each with its file locations.
- `BASELINE.md`: the metrics from step 2, and the commands that verify a batch (build, type check, lint, tests). Write `none` for a check the project does not have.
- `TASKS.md`: the scored task pool. Each task has an id, a title, its value, its risk, its score and a status: `todo`, `done`, `blocked` (name the pending decision), or `reverted` (give the reason).
- `PROGRESS.md`: one entry per finished batch (task id, commit, verification), then the final summary.
- `PENDING_DECISIONS.md`: the decisions only a human can make (see "Escalation").
- `adr/NNNN-<slug>.md`: one ADR per non-trivial decision: context, decision, consequences.

## Steps

1. **Set up the workspace.**
   Run `git status` and `git branch --show-current`, each on its own.
   - When `docs/architecture/PROGRESS.md` exists on the current branch, and the branch is not the default branch, this run resumes earlier work. Read `PROGRESS.md`, `TASKS.md` and `PENDING_DECISIONS.md`, then go to step 3.
   - Otherwise, ask one question. **New worktree** (Recommended): create the branch `refactor/architecture-governance` in a new worktree, with your agent's worktree tool (`EnterWorktree` in Claude Code), or with `git worktree add <path> -b <branch>`. Give the path in the description: a directory next to the repository, never inside it. **This checkout**: create the branch here. Offer it only when `git status` is clean. **Stop**.
   - Never touch the uncommitted changes of the user's checkout.
   - Then follow "Running under /goal".

2. **Discover (Phase 0).** Do not change source code in this step.
   Learn the business domain, the architecture, the tech stack, the test coverage and the production constraints. Read `git log` for the intent behind the code. Find the verify commands in the CI configuration, the package manifests, the build files and the agent instruction files. Run each one, and show its output (Hard constraint 8). When `docs/architecture/` already has some of the files in "The record", read and update them. Do not create them again.
   Write the files in "The record", except `PROGRESS.md`. `BASELINE.md` holds: the test pass rate, the coverage, the lint warnings, the cycle count, the duplicate count and the build time. Score each candidate task in `TASKS.md` (see "Task priority"). Commit these files as one commit.

3. **Pick a task.**
   Take the `todo` task with the highest score that is safe now. Prefer a task that unblocks others. Skip a task that needs a pending decision.

4. **Run the batch loop.** Complete every step before you start the next task.
   1. **Scope**: find every real caller and dependency by searching. Never assume one.
   2. **Design**: propose at least 2 options. Pick the one with the lowest total system complexity. Apply the **Deletion Test** to each layer: when you delete it, does the complexity disappear, or does it spread to the callers? Keep only the layers that absorb complexity.
   3. **Baseline**: when tests do not cover the behavior you change, add characterization tests first.
   4. **Migrate**: move all callers to the canonical implementation.
   5. **Delete**: remove the superseded implementation.
   6. **Review**: read the full diff again as a skeptical reviewer, or give it to a separate review agent. Look for behavior changes, missed callers and leaky abstractions.
   7. **Verify**: run the build, the type check, the lint and the full test suite with the commands in `BASELINE.md`. Show the output.
   8. **Guard**: add an automated check that stops a regression, for example an import-boundary rule that bans the old module. Use the tools the project already has (lint rules, types, a test) before you add a new one. When no check fits, say why in the commit message.
   9. **Record**: update `TASKS.md` and `PROGRESS.md`, and add an ADR for a non-trivial decision. Commit the code and these files together.

   When verification fails and you cannot find the fix with reasonable effort (at most 3 attempts), revert the batch. Discard only this batch's uncommitted changes on the dedicated branch: `git restore --staged --worktree -- <path>` for each changed file, and delete each file the batch created. Set the task to `reverted` with the reason, commit `TASKS.md`, and go to step 3.

   Then go to step 3. Do not ask the user whether to continue between batches.

5. **Stop.**
   Stop when every high-value task in `TASKS.md` is `done` or `blocked`, or no improvement that remains is safe without human input. Then:
   1. Move each task that is not `done` to `PENDING_DECISIONS.md`: a `blocked` task under the decision it waits for, a `reverted` task with the reason it failed, a `todo` task with its score and why you did not take it. In `TASKS.md`, mark each one with the decision it moved to.
   2. Run the build, the type check, the lint and the full test suite with the commands in `BASELINE.md`, after the last change. Show the output.
   3. Write the final summary in `PROGRESS.md`: the metrics against `BASELINE.md`, what you consolidated or deleted, the guardrails you added, and the pending decisions. Commit it.
   4. Tell the user the branch name, the worktree path, the number of commits, and the decisions in `PENDING_DECISIONS.md` that wait for them.

## Running under /goal

This skill runs many batches. Without `/goal`, the run can end when your turn ends. With it, the agent goes on until the goal's condition holds. Do this only when your agent has a `/goal` command (Claude Code has one). Skip it when this conversation already set a `/goal` that names mreq-govern.

Ask one question, together with the question of step 1 when you ask that one:
- **Use /goal** (Recommended): finish step 1, then show the command below in a code block, and stop. Say that this skill is now in the conversation, so the goal can follow it. The next turn starts at step 2, or at step 3 when this run resumes earlier work. Never type or run the command yourself.
- **Go on without /goal**: continue now. Say that the files in "The record" let a later `/mreq-govern` resume the work.

```
/goal Following the mreq-govern skill: every task in docs/architecture/TASKS.md is marked done or moved to docs/architecture/PENDING_DECISIONS.md, PROGRESS.md contains the final summary, and the last run of build, typecheck, lint and the full test suite exits 0 with its output shown in the conversation.
```

## Escalation

Do not implement these: product decisions, major architectural changes, breaking migrations, data or schema changes, and changes to an external contract. Record each one in `docs/architecture/PENDING_DECISIONS.md` with its context, the options and your recommendation. Set the tasks it blocks to `blocked`. Then continue with independent tasks. Do not ask the user.

## Task priority

Score each candidate task as **value ÷ risk**:
- **value**: the complexity the task removes × how often the area changes (read `git log` for that file or directory).
- **risk**: the blast radius × how weak the test coverage is.

## Target properties

- **Single source of truth**: each business rule, data definition, config value, piece of state and design token has one authoritative home.
- **Canonical implementation**: one responsibility has one standard implementation. Remove parallel implementations, duplicated logic, stale patches and meaningless compat layers. Keep compat code only when it has a real caller or an explicit external contract.
- **Deep modules** (Ousterhout): hide complexity behind small, stable interfaces. Remove shallow pass-through layers and leaky abstractions.
- **High cohesion, low coupling**: each module has a clear responsibility, an owner and a dependency direction. No cycles, no hidden coupling, no layer-skipping, no shared mutable state.
- **Locality of change**: a change to one business concept touches one logical location.
- **Deletion over accumulation**: remove complexity before you add structure.
- **Enforceable architecture**: encode each rule you establish as a machine check: types, lint, AST or import-boundary rules, contract tests, CI.

## Governance areas

UI components and design system · domain logic and models · API and data contracts · state management and data flow · data access and caching · config and env vars · error handling and retries · logging and observability · auth and permissions · naming, directory structure and module boundaries · shared utilities and infrastructure · tests, build and dev tooling

## Acceptance criteria

- Every core business concept has one documented authoritative implementation.
- Every core module has a clear responsibility and a documented public interface.
- No undocumented duplicate implementations of the same semantics.
- No unapproved circular dependencies between core modules.
- Domain logic is decoupled from UI, storage, frameworks and external services.
- A new feature can be built inside a clear module boundary.
- CI enforces the key architectural rules automatically.
- All existing functionality, data compatibility and external contracts are preserved.
