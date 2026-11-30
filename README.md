# jstack

Agent skills for Claude Code (and any agent that reads `SKILL.md`).

| Skill | What it does |
|-------|--------------|
| [`be-delusional`](skills/be-delusional) | Rewrites a tame prompt into an order-of-magnitude version with a hard invariant and a proof bar. By [Dan McAteer](https://github.com/DannyMac180/skills). |
| [`make-it-impossible`](skills/make-it-impossible) | Mines a repo for mistakes that keep repeating and makes each one impossible: architecture, then types, then lints, then tests, each proven on a real past mistake and shipped as its own PR. Needs [pstack](https://github.com/cursor/plugins/tree/main/pstack). |

The two pair well. `make-it-impossible` is the kind of prompt `be-delusional`
writes, turned into a repeatable skill.

## Install

As a Claude Code plugin:

```text
/plugin marketplace add JakeSwinford/jstack
/plugin install jstack@jstack
```

Or copy the skills you want:

```sh
git clone https://github.com/JakeSwinford/jstack
cp -r jstack/skills/* ~/.claude/skills/
```

Or tell your agent:

```text
Install the AI agent skill at https://github.com/JakeSwinford/jstack/tree/main/skills/make-it-impossible
```

## License

MIT. `be-delusional` is © Dan McAteer and keeps its own [LICENSE](skills/be-delusional/LICENSE).
