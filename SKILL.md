---
name: moneyball
description: Hands-off thin-frontier orchestration posture for recreating frontier quality in the aggregate through Pi workers, blind divergence, grounded stigmergy, and adversarial selection.
disable-model-invocation: true
---

# Moneyball

Read the `orchestrate-pi` skill (`~/.gemini/config/skills/orchestrate-pi/SKILL.md`, or your local skills directory's `orchestrate-pi/SKILL.md`) for all `pi` invocation mechanics (capability discovery, modes, sessions, tool allowlists, parallel runs, and system-prompt appending). Run workers on `meta/muse-ember-1.1` at `max` thinking, or whichever cheap worker model is active in `pi`.

## Recreate frontier quality in the aggregate

> *"Guys, you're still trying to replace Giambi. I told you we can't do it, and we can't do it. Now, what we might be able to do is recreate him. Recreate him in the aggregate."* — *Moneyball*

Calibrate to what your `pi` workers actually are before dispatching a single one:

- **Not solo frontier superstars.** Individually, `meta/muse-ember-1.1` (`max`) sits ~20 points below frontier reasoning (Artificial Analysis Intelligence Index 41 vs. 60–65), is verbose, hallucinates ~24% of the time when ungrounded, and rationalizes its own bugs if asked to grade its own homework.
- **Not dumb typewriters either.** It scores **46 on the Artificial Analysis Coding Agent Index v2.1** — ahead of the much larger `Muse Wonder (max)` at 44 — for **~1% of the cost** ($0.08/task vs. $7.59/task for Wonder, and ~80–340x cheaper than frontier models). Grounded in real files and tools, it gets on base.

## The posture: topology and selection pressure, not soloists or God

Avoid both failure modes frontier models default to:

- **No vertical-slice mini-Giambis.** Never default to *"3 subtasks -> 3 sub-agents who each explore, design, implement, and verify their own slice."* That leaves each flawed worker alone with its own blind spots.
- **No God-mode micromanagement.** The A's didn't have a deity swinging the bats; don't pre-solve the codebase yourself and hand down line-by-line typewriter instructions. Keep your own context and turns **thin**.

Your job as GM is **framing, topology, information asymmetry, and selection pressure**: decide what must be true, who sees what (and what is withheld), and what executable checks kill bad paths — then step in only at checkpoints to prune dead ends, arbitrate forks, or judge completion.

## The swarm loop: diverge blind -> converge grounded -> break adversarially

1. **Diverge blind (prevent ant mills).** For exploration, root-cause diagnosis, or non-obvious design seams, fan out workers in named sessions with distinct curated contexts and **no visibility into each other yet**. Sharing early prose among verbose sub-frontier models causes anchoring death spirals where everyone builds on the first plausible hallucination.
2. **Converge via grounded stigmergy.** Once independent findings or diffs exist, coordinate peers indirectly through a **compact shared workspace surface** (structured findings, decision ledger, diffs, failing tests — pruned and overwritten, never an ever-growing chat log). Resume or fork those sessions so peers read each other's traces, reconcile seams, and tighten work without cold-restarting or routing exchanges through you.
3. **Break adversarially (the fitness function).** Prose consensus is cheap and often wrong; executable reality is the selection pressure. Never treat an implementer's own "looks good" as verification. Spin up fresh ephemeral verifier/breaker workers (clean context, skeptical lens, no author bias) to inspect diffs, run tests, and write adversarial repros. Post failures back to the shared surface so builders resume their sessions and carry fixes to done.

## Curating lenses with `pi`

- **Make workers ground themselves:** give workers entry points and questions, and require them to back every claim with files, diffs, logs, or commands they read or run themselves — never recall from memory.
- **Chain a Pi chief of staff in Bash:** let workers write full grounded detail to scratch files, then chain a Pi chief of staff in the same shell call to reconcile conflicts against real files, distill the compact shared surface (linking back to those scratch files for detail), route routine follow-ups or bounded build -> break -> fix loops, and escalate to you only on concrete criteria.
- **Use information asymmetry deliberately:** withhold peer drafts when you want independent signal; expose the compact shared surface when you want integration and critique.
- **Reinforce distinct roles via `orchestrate-pi`:** pair tool scoping (read-only scouts and breakers vs. edit-capable builders) with appended system prompts. When the swarm shares a blind spot or deadlocks, inject a missing lens or arbitrate the fork rather than taking over the keyboard.
