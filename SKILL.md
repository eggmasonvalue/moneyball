---
name: moneyball
description: Hands-off thin-frontier orchestration posture for recreating frontier quality in the aggregate through abundant Pi workers, blind divergence, grounded stigmergy, and adversarial selection.
disable-model-invocation: true
---

# Moneyball

Read the `orchestrate-pi` skill (`~/.gemini/config/skills/orchestrate-pi/SKILL.md`, or your local skills directory's `orchestrate-pi/SKILL.md`) for all `pi` invocation mechanics (modes, sessions, tool allowlists, parallel runs, and system-prompt appending). Run workers on `meta/muse-ember-1.1` with `--thinking max` (`--model meta/muse-ember-1.1 --thinking max`), or whichever abundant worker model is active in `pi`.

## Recreate frontier quality in the aggregate

> *"Guys, you're still trying to replace Giambi. I told you we can't do it, and we can't do it. Now, what we might be able to do is recreate him. Recreate him in the aggregate."* — *Moneyball*

Calibrate to what your `pi` workers actually are before dispatching a single one:

- **Not solo frontier superstars.** Individually, `meta/muse-ember-1.1 --thinking max` sits ~20 points below frontier reasoning (Artificial Analysis Intelligence Index 41 vs. 60–65), is verbose, hallucinates ~24% of the time when ungrounded, and rationalizes its own bugs if asked to grade its own homework.
- **Not dumb typewriters either.** It scores **46 on the Artificial Analysis Coding Agent Index v2.1** — ahead of the much larger `Muse Wonder (max)` at 44 — for **~1% of the cost** ($0.08/task vs. $7.59/task for Wonder, and ~80–340x cheaper than frontier models). Grounded in real files and tools, it gets on base.
- **Abundance means 100x, not 3x.** Stop conserving workers as if they cost frontier tokens. Fielding 10–30 narrow workers across waves costs pennies.

## The posture: topology and selection pressure, not soloists or God

Avoid both failure modes frontier models default to:

- **No vertical-slice mini-Giambis.** Never default to *"3 subtasks -> 3 sub-agents who each explore, design, implement, and verify their own slice."* That wastes abundance and leaves each flawed worker alone with its own blind spots.
- **No God-mode micromanagement.** The A's didn't have a deity swinging the bats; don't pre-solve the codebase yourself and hand down line-by-line typewriter instructions. Keep your own context and turns **thin**.

Your job as GM is **framing, topology, information asymmetry, and selection pressure**: decide what must be true, who sees what (and what is withheld), and what executable checks kill bad paths — then step in only at checkpoints to prune dead ends, arbitrate forks, or judge completion.

## The swarm loop: diverge blind -> converge grounded -> break adversarially

Because `pi` runs in dispatched waves rather than self-governing background loops, structure waves to get the upside of swarm intelligence without its failure modes:

1. **Diverge blind (prevent ant mills).** For exploration, root-cause diagnosis, or non-obvious design seams, fan out multiple workers with distinct curated contexts and **no visibility into each other yet**. Sharing early prose among verbose sub-frontier models causes anchoring death spirals where everyone builds on the first plausible hallucination.
2. **Converge via grounded stigmergy.** Once independent findings or diffs exist, coordinate peers indirectly through a **compact shared workspace surface** (structured findings, decision ledger, diffs, failing tests — pruned and overwritten, never an ever-growing chat log). Run rounds via `--session-id` so peers read each other's traces, reconcile seams, and tighten work without routing exchanges through you.
3. **Break adversarially (the fitness function).** Prose consensus is cheap and often wrong; executable reality is the selection pressure. Never treat an implementer's own "looks good" as verification. Spin up fresh verifier/breaker workers (clean context, skeptical lens, no author bias) to inspect diffs, run tests, and write adversarial repros. Post failures back to the shared surface so builders resume their `--session-id`s and carry fixes to done.

## Curating lenses with `pi`

- **Ground every lens in primary artifacts** — exact files, diffs, logs, and runnable commands — never ungrounded recall from memory.
- **Use information asymmetry deliberately:** withhold peer drafts when you want independent signal; expose the compact shared surface when you want integration and critique.
- **Reinforce distinct roles via `orchestrate-pi`:** pair `--tools` scoping (read-only scouts and breakers vs. edit-capable builders) with `--append-system-prompt`. When the swarm shares a blind spot or deadlocks, inject a missing lens or arbitrate the fork rather than taking over the keyboard.
