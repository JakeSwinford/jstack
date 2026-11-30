# Make it impossible

Point it at a repo and it finds the mistakes agents and humans keep repeating
there, then makes each one impossible to repeat instead of writing it down.

It works through a ladder for every mistake: architecture first, then types,
then a lint whose error names the fix, then a test. Every new check must fail on
a real past mistake before it ships, and each step lands as its own PR.

## The prompt behind it

```text
Use /poteto-mode on this repo. First, find the mistakes agents and humans keep
repeating here: read the git log, past bug fixes and review comments. Then make
each one impossible instead of documenting it. Try architecture first, then
types, then a lint whose error names the fix, then a test. Delete comments that
restate code, and encode the constraint behind any comment that matters
(/no-comments). Where concurrency, retries or state machines cause real bugs,
write a formal model that replays a past bug and fails on it
(/create-formal-verification-skill), and run it in CI. Replace unit tests that
pin implementation with those models plus real DB and e2e tests, but keep every
test that guards security or legal behavior. Ship one verifiable PR per step,
and prove each check catches a real past mistake before you trust it.
```

## What it does

1. **Mines the repeats** from fix commits, files that get fixed again and again,
   PR review comments, and the rules in CLAUDE.md, AGENTS.md and CONTRIBUTING.
   It builds a ranked ledger with evidence links.
2. **Makes each one impossible** with the highest rung that works, then deletes
   the doc line that used to warn about it.
3. **Cleans comments** with `/no-comments`, and encodes the constraint behind
   each comment that guards one.
4. **Models real concurrency bugs** with `/create-formal-verification-skill`.
   The model must replay the past bug, and it runs in CI.
5. **Rebalances tests.** Implementation-pinned unit tests give way to models,
   real-DB tests and e2e tests. Security and legal tests are never removed.
6. **Proves every check** by reintroducing a real past mistake and watching the
   check fail, then pass once it's gone.
7. **Ships one PR per step**, each with its evidence, mechanism and proof.

## Requirements

[pstack](https://github.com/cursor/plugins/tree/main/pstack), for
`/poteto-mode`, `/no-comments` and `/create-formal-verification-skill`:

```text
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

You also need `gh`, authenticated, to read review comments and open PRs.

## Usage

```text
/make-it-impossible
/make-it-impossible packages/billing
/make-it-impossible only the last 6 months
```
