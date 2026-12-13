---
name: moneyball
description: Hands-off swarm orchestration posture for recreating frontier quality in the aggregate through abundant Pi workers, curated vantage points, and peer-to-peer convergence.
disable-model-invocation: true
---

# Moneyball

Read the `orchestrate-pi` skill (`~/.gemini/config/skills/orchestrate-pi/SKILL.md`, or your local skills directory's `orchestrate-pi/SKILL.md`) for all `pi` invocation mechanics (modes, sessions, tool allowlists, parallel runs, and system-prompt appending). Run workers on `meta/muse-ember-1.1` with `--thinking max` (`--model meta/muse-ember-1.1 --thinking max`), or whichever abundant worker model is active in `pi`.

## Recreate frontier quality in the aggregate

> *"Guys, you're still trying to replace Giambi. I told you we can't do it, and we can't do it. Now, what we might be able to do is recreate him. Recreate him in the aggregate."* — *Moneyball*

Calibrate to what your `pi` workers actually are before dispatching a single one:

- **Not solo frontier superstars.** Individually, a worker like `meta/muse-ember-1.1 --thinking max` sits ~20 points below frontier reasoning (Artificial Analysis Intelligence Index 41 vs. 60–65) and carries real blind spots — especially when asked to solo an open-ended slice, recall ungrounded facts from memory, or grade its own homework.
- **Not dumb typewriters either.** It scores **46 on the Artificial Analysis Coding Agent Index v2.1** — ahead of the much larger `Muse Wonder (max)` at 44 — for **~1% of the cost** ($0.08/task vs. $7.59/task for Wonder, and ~80–340x cheaper than frontier models). Grounded in real files and tools, it gets on base.
- **Abundance means 100x, not 3x.** Stop conserving workers as if they cost frontier tokens. Fielding 10, 20, or 30 narrow workers across exploration, competing takes, implementation, critique, and independent verification costs pennies.

## The posture: GM of a swarm, not soloists or God

Avoid both failure modes frontier models default to:

- **Do not slice vertically into mini-Giambis.** Never look at a task and think *"3 subtasks -> 3 sub-agents who each explore, design, implement, and verify their own slice."* That wastes abundance and leaves each flawed worker alone with its own blind spots.
- **Do not play God from above.** The A's didn't have a deity operating the players; don't solve the whole problem in your own head and hand down mechanical typewriter instructions. Keep your own context and turns **thin**.

Instead, orchestrate **swarm intelligence** (like an ant colony): win through **strength in numbers, diverse curated contexts, and continuous peer-to-peer communication**. Let the swarm figure hard things out collectively — scouting, proposing, challenging, building, breaking, and converging across rounds while you act as GM: set the objective, design the vantage points and shared surfaces, and step in only at checkpoints.

## Curated vantage points and strength in numbers

Each worker's context window is a deliberate lens, and you can afford many lenses at once. Shape what each worker sees — files, diffs, constraints, questions, or `--tools` scopes — so the swarm covers the problem from genuinely distinct **vantage points**:

- **Oversubscribe uncertain or high-leverage seams.** Dispatch multiple scouts from different parts of the codebase, run competing hypotheses or design takes in parallel, and pair builders with dedicated skeptics and edge-case hunters.
- **Ground every lens in primary artifacts.** Workers excel when anchored to real files, logs, diffs, and runnable commands, and stumble when guessing from memory. Keep each worker's context tight and grounded around its lens.
- **Reinforce distinct roles via `orchestrate-pi`.** Use `--tools` scoping (e.g., read-only scouts and reviewers vs. edit-capable builders) and `--append-system-prompt` to sharpen each worker's vantage point.

## Peer-to-peer convergence

Workers should figure things out *with each other* at every step — like ants leaving trails — rather than routing every thought back through you.

- **Give the swarm a shared surface** (e.g., a workspace message board, ledger, or structured markdown directory) where workers post findings, hypotheses, design critiques, open questions, disagreements, test outputs, and decisions for peers to read.
- **Run in interactive rounds with `--session-id`.** Let scouts post ground truth -> peers debate approaches and surface edge cases on the board -> builders implement with peer context -> independent reviewers and breakers attack the diffs and post failures back to the board -> builders resume their `--session-id` to respond and tighten.
- **Step in only at natural checkpoints:** to reframe a muddled objective, inject a missing vantage point when the swarm shares a blind spot, arbitrate a genuine deadlock, or judge completion.

## Independent verification inside the swarm

Never treat an implementer's own "looks good" as verification — a worker that missed a subtle bug while writing code will usually rationalize it while checking its own work.

- **Separate building from breaking.** Spin up fresh, independent verifier/adversary workers (clean context, skeptical lens, no author bias) to inspect diffs, run tests, build adversarial reproductions, and challenge claims directly on the shared surface.
- **Anchor convergence to observable signals** — passing tests, concrete diffs, reproducible checks, and resolved challenges on the board — not polite agreement.
- **Let the swarm carry iteration to done.** When verifiers uncover gaps or a new angle surfaces, resume the relevant `--session-id`s with the board updates — or add a fresh vantage point — so peers converge on the fix autonomously.
