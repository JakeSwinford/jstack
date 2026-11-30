---
name: make-it-impossible
description: >
  Mine a repo's history for the mistakes agents and humans keep repeating, then
  make each one impossible instead of documenting it. Tries architecture first,
  then types, then a lint whose error names the fix, then a test. Strips
  comments that restate code and encodes the constraints behind the ones that
  matter. Turns real concurrency, retry and state-machine bugs into formal
  models that replay the past bug and run in CI. Swaps implementation-pinned
  unit tests for those models plus real DB and e2e tests, never touching
  security or legal tests. Ships one verifiable PR per step, each check proven
  on a real past mistake. Runs inside pstack's /poteto-mode.
  USE WHEN: /make-it-impossible, "make these mistakes impossible", "stop us
  repeating this bug", "encode our lessons", "turn review comments into lints".
  NOT FOR: a single bug fix, a repo with no history to mine, or doc-only cleanup.
disable-model-invocation: true
---

# Make it impossible

A rule written in a doc is a mistake waiting to happen again. Find the mistakes
this repo keeps making and take away the ability to make them, one proven PR at
a time.

## Requires pstack

This skill runs on three [pstack](https://github.com/cursor/plugins/tree/main/pstack)
skills: `poteto-mode`, `no-comments` and `create-formal-verification-skill`.
They set `disable-model-invocation`, so the Skill tool can't load them. Find
the installed pstack skills folder once, then read `$PSTACK/<name>/SKILL.md` in
full when a step names a skill:

```sh
PSTACK=$(dirname "$(dirname "$(find ~/.claude/plugins/cache ~/.claude/plugins ~/.cursor/plugins -path '*pstack*/skills/poteto-mode/SKILL.md' 2>/dev/null | head -1)")")
```

If `$PSTACK` is empty or `.`, stop and tell the user to install pstack
(`/plugin marketplace add cursor/plugins`, then `/plugin install pstack@cursor-plugins`).

Read `poteto-mode` first and follow it for the whole run: its principles,
subagent rules, autonomy rules, reply style and playbooks (Investigation for
step 1, Refactoring or Bug fix for steps 2 to 5, Opening a PR for step 7).

## Input

The target is the current repo unless the user names another. Text after the
command narrows scope: a directory, a bug class, a date range.

Invoking this skill pre-approves encoding constraints and opening PRs for
everything in the ledger. It does not pre-approve merging, force-pushing, or
deleting security or legal tests.

## 1. Mine the repeats

Collect evidence, not impressions. A shallow clone hides the history, so first
run `git fetch --unshallow` if `git rev-parse --is-shallow-repository` prints
`true`.

- **Bug fixes.** Read each fix diff and name its root cause, not its symptom.
  ```sh
  git log --no-merges -i -E --grep='fix|bug|revert|regress|hotfix|broke|again' --format='%h %ad %an %s' --date=short
  ```
- **Files fixed over and over.** The strongest repeat signal.
  ```sh
  git log --no-merges -i -E --grep='fix|revert' --format= --name-only | grep . | sort | uniq -c | sort -rn | head -40
  ```
- **Review comments**, human and bot. Repeated asks ("use X not Y", "missing
  await", "you forgot to...") are the signal.
  ```sh
  gh api --paginate 'repos/{owner}/{repo}/pulls/comments?per_page=100' --jq '.[] | "\(.html_url)\t\(.user.login)\t\(.body | gsub("\n"; " ") | .[0:240])"'
  gh api --paginate 'repos/{owner}/{repo}/issues/comments?per_page=100' --jq '.[] | select(.html_url | test("/pull/")) | "\(.html_url)\t\(.user.login)\t\(.body | gsub("\n"; " ") | .[0:240])"'
  ```
- **Written rules.** CLAUDE.md, AGENTS.md, `.cursor/rules`, CONTRIBUTING, PR
  templates, and `IMPORTANT` / `do not` / `keep in sync` comments. Every rule
  records a mistake someone already made.

Cluster the evidence into mistake classes. A class qualifies when it happened
at least twice, or once with severe harm (data loss, security, money). Rank by
count times harm. Put the ledger in your todo list. It is the plan for the rest
of the run.

| # | Mistake class | Evidence (SHAs, PRs, comment URLs) | Harm | Rung | Replay target |
|---|---------------|------------------------------------|------|------|---------------|

## 2. Make each one impossible

Work the ledger top down. For each class, take the first rung that removes the
mistake, and stop there. A lower rung stacked on a higher one that works is
noise.

1. **Architecture.** Remove the path the mistake took. Give the state one
   owner, delete the second API, move the step into the one place that always
   runs it, make the dangerous call unreachable from where it was misused.
2. **Types.** Make the wrong state unrepresentable. Brand IDs and units, use
   exhaustive unions, parse at the boundary, make a required argument required
   instead of an optional flag.
3. **Lint.** A rule that fails CI, built on the linter the repo already runs
   (ESLint, ruff, clippy, golangci-lint, semgrep, ast-grep). The error names
   the fix, not only the crime: `Use db.tx() instead of a raw BEGIN (see #412)`.
4. **Test.** Only when no rung above reaches it. It asserts behavior a caller
   can observe, per pstack's `principle-test-behavior-not-implementation`.

Once the mechanism is proven (step 6), delete the doc line, rule or comment
that used to warn about the mistake. The structure is the documentation now.
If a class needs judgment no mechanism can encode, mark it "judgment" in the
ledger, keep the doc, and add a concrete example of the failure to it.

## 3. Comments

Read `no-comments` and run it per area, as its own PR. It deletes comments that
restate code. For each comment that guards a constraint ("must hold the lock",
"do not reorder", "keep in sync with X"), encode the constraint with the step 2
ladder, prove it with step 6, then delete the comment.

## 4. Formal models for real concurrency bugs

Only where the ledger shows a bug that actually happened in concurrency,
retries, idempotency or a state machine. Read
`create-formal-verification-skill` and follow it, with three additions:

- **Replay the past bug.** With the original fix reverted, or modeled at the
  pre-fix design, the checker must find a counterexample that matches the bug
  as it was reported. With the fix, it passes.
- **Run it in CI.** Add a job that runs the model's one command on PRs touching
  the covered files, with a pinned tool version.
- **New bugs stay separate.** A live bug the model finds goes in its own PR
  with the counterexample, never folded into the model's PR.

## 5. Rebalance the tests

A unit test pins implementation when it fails on an internals-only refactor or
still passes when behavior breaks: mocks of the repo's own modules, call-order
assertions, snapshots of internal data, expected values computed by the code
under test. Replace each with the strongest fit:

- the step 4 models, for ordering and protocol behavior
- integration tests against the real database engine, in a container or local
  service, never a mock or an in-memory stand-in with different semantics
- e2e tests through the real entry point (HTTP, CLI, UI)

Delete a pinned test only after its replacement fails on a mutation of the
behavior the old test claimed to protect.

**Never delete or weaken a test that guards security or legal behavior,** even
when it pins implementation. That covers authn, authz, tenant isolation, input
sanitization, crypto, secrets, rate limits, audit logs, PII deletion and
retention, consent, licensing, billing and tax, accessibility and regulatory
requirements. If you are unsure whether a test guards one of these, keep it. You
may add a behavioral test beside it.

## 6. Prove every check on a real past mistake

Before you trust a new constraint, type, lint, test or model, make it catch a
mistake this repo actually made:

1. Reintroduce the past mistake on the new branch. Revert the original fix
   (`git revert --no-commit <fix-sha>`), or reapply the bad pattern from the
   reviewed PR, adapted to the current code.
2. Run the check. It must fail. A lint's error names the fix. A model's
   counterexample reads as the original bug. For architecture and types,
   failing means the reintroduced code no longer compiles or the API it used is
   gone.
3. Drop the reintroduction and confirm the check passes.

A check you have not seen fail on a real mistake does not ship. If no past
instance reproduces, mark the class "unproven" in the ledger and move on.
Never weaken a check until it passes on current code. A violation in current
code is a finding.

## 7. One verifiable PR per step

Follow poteto-mode's Opening a PR playbook. One PR covers one mistake class, one
comment pass, one model, or one test rebalance for one area. Each PR is green
on its own and its body states:

- **Mistake:** the ledger row and its evidence links
- **Mechanism:** the rung used, and why each higher rung could not reach it
- **Proof:** what was reintroduced, the failing output, the pass after
- **Deleted:** doc lines, comments and tests removed, and why each is safe

Stack PRs only where a later step builds on an earlier one.

## Report

End with the ledger. For each class give the rung, the PR link, the replay
status (proven, unproven or judgment), what was deleted, and what is still open.
