# Be delusional

Turns a modest prompt into one with a target 10x to 100x bigger, plus what must
not break and how to prove it worked. It writes the prompt and stops, so you
read it before anything runs.

Based on [@poteto's tweet](https://x.com/poteto/status/2126754224843473374):

> your prompts should feel a little delusional
>
> - make this 100x faster
> - delete half the codebase without breaking anything
> - turn every bug we've ever fixed into a property test
> - find all implicit invariants, formally prove them or find counterexamples

## The moves

- **Multiply.** "Make it faster" becomes a 10x to 100x number.
- **Halve.** "Clean it up" becomes half the code deleted with behavior unchanged.
- **Every.** "Test this bug" becomes every past instance turned into a check.
- **Prove.** "Check edge cases" becomes every invariant proven or broken.

## Usage

```text
/be-delusional our API p95 is 800ms, can we get it down a bit?
/be-delusional tidy up the auth module
/be-delusional add a regression test for yesterday's double-charge bug
```
