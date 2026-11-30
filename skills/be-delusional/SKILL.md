---
name: be-delusional
description: >
  Rewrite a prompt so its target sits an order of magnitude past what the user
  asked for, anchored by what must not break and how success gets measured.
  Based on @poteto's "your prompts should feel a little delusional". Use for
  /be-delusional, "be delusional", "10x this prompt", "make this ask bigger".
  Not for small mechanical edits, or work where the smallest safe patch is the
  point.
---

# Be delusional

From [@poteto](https://x.com/poteto/status/2126754224843473374):

> your prompts should feel a little delusional
>
> - make this 100x faster
> - delete half the codebase without breaking anything
> - turn every bug we've ever fixed into a property test
> - find all implicit invariants, formally prove them or find counterexamples

A small target gets a small change. A target the current design can't reach
forces a new design. This skill rewrites the user's prompt to carry that kind
of target. It does not run the prompt.

## What to rewrite

The text after `/be-delusional`. With nothing after it, the user's last
request. With no request at all, ask for one in a single line.

## Get the real baseline

When the prompt is about a repo you can see, measure before you multiply. Time
the slow path, count the lines or dependencies, count the fix commits, list the
states. A delusional target needs a real number to be delusional about.

## Pick a move

Each move is one line of the tweet. Pick the one that serves the prompt's own
goal, or combine two that reinforce each other.

| Move | Turns | Into |
|------|-------|------|
| Multiply | "make it faster / smaller / cheaper" | a 10x to 100x number on the metric that matters |
| Halve | "clean it up", "simplify" | half the code, config or steps deleted, behavior unchanged |
| Every | "add a test for this bug" | every past instance, found in history, as a permanent check |
| Prove | "check the edge cases" | every invariant proven, or broken by a counterexample |

Stay on the prompt's axis. A speed prompt gets a speed target, not new features.

## Anchor it

The bigger the target, the stronger the pull to cheat. Every rewrite carries
two anchors:

- **Can't break:** the behavior, contract or test suite that must hold exactly
  as before.
- **Proven by:** the benchmark, diff stat, test run or checker output that
  settles whether it worked. If the run hits a real limit first, it reports the
  measured limit and what it gained, never a quietly softened target.

"Much better" and "robust" don't count. Use a number, "every", "all", "zero",
or a proof.

## Reply

1. One line each for what the original prompt settles for, the move, the new
   target, and the two anchors.
2. The rewritten prompt in one fenced block, in the user's voice, ready to
   paste. It names the baseline, the target, what can't break, and the proof.
3. One line offering to run it. Wait for a yes.
