# Open Agent Governance Kit

*Audit and accountability for small organizations that run AI agents.*

**Version:** 0.1, public first draft · **Status:** Defined (see [Honest labels](#honest-labels)) · **License:** [CC BY 4.0](LICENSE)

---

## Why this exists

Small organizations are putting AI agents to work right now. A five-person nonprofit can run agents that read email, write code and spend money. They have no security team, no audit function and no budget for enterprise governance tools.

When something goes wrong, nobody can say which agent did what, or on whose authority.

This kit gives a small team the controls a large company would buy, in plain files you can read, change and keep in version control. It works with any model provider and any agent platform.

## What's inside

| Part | What it answers | File |
|---|---|---|
| 1. Authority levels | Who can act alone, and on what? | [01-authority-levels.md](01-authority-levels.md) |
| 2. Approval gates | Which actions always need a human yes? | [02-approval-gates.md](02-approval-gates.md) |
| 3. Auditor pattern | Who checks the agents, and who can stop one? | [03-auditor-pattern.md](03-auditor-pattern.md) |
| 4. Model change test | How do you switch models without guessing? | [04-model-change-test.md](04-model-change-test.md) |
| Templates | Fill-in files for your own setup | [templates/](templates/) |
| Worked example | The whole kit, filled in for one small organization | [examples/community-pantry.md](examples/community-pantry.md) |

## Start in one afternoon

You don't need all of it on day one. Do these five things in order.

1. **Name your agents and your people.** Fill in [templates/authority-map.md](templates/authority-map.md): every agent, what it's for, and the human who answers for it.
2. **Write one charter per agent.** Use [templates/agent-charter.md](templates/agent-charter.md). One page: what it may do, what it may not, who it reports to.
3. **Turn on the gates.** Go through [templates/approval-gates-checklist.md](templates/approval-gates-checklist.md) and decide who says yes to each risky action, and where that yes must come from.
4. **Start the record.** Create an audit log from [templates/audit-log.md](templates/audit-log.md) somewhere your agents can't edit.
5. **Pick your auditor.** A person for now is fine. Read [03-auditor-pattern.md](03-auditor-pattern.md) and write down who can pause an agent.

Then put the folder where your agents read it at the start of every session, and make it read-only to them.

## Five rules the whole kit rests on

1. **Every agent has one human who answers for it.**
2. **An agent never edits its own rules.** Governance files are read-only to the agents they govern.
3. **Risky actions wait for a human yes,** given in a channel you trust, for that one action.
4. **The record lives where the agents can't rewrite it.**
5. **Someone independent can pause any agent,** and only a human can let it run again.

## Honest labels

A file enforces nothing by itself. Governance won't stop every failure. It makes failures easier to notice, gives the next decision an owner, and leaves evidence of what happened.

So every part of this kit carries one honest label for how far it has been tested:

| Label | Meaning |
|---|---|
| **Defined** | Written down. Not yet run. |
| **Exercised** | Rehearsed on purpose, with the result recorded. |
| **Proven** | Worked in a real case, for what that case covered. |

Use the same labels for your own rules. A rule you've never watched run is a rule you're assuming.

## Where this comes from

The kit is drawn from the governed multi-agent system that runs [The Xenessa Project](https://xenessa.ai), a small company where agents on models from several providers work under one written set of rules. The parts of that system that held up in daily use are written here in a form any small organization can adopt.

## Need help putting this in place?

The kit is built so a small team can adopt it on its own, and questions are welcome in [Discussions](../../discussions), where the answers help the next team too.

If you'd rather have hands-on help setting it up for your agents and your people, write to fit@xenessa.ai.

## Contributing

This is a first public draft. Issues and pull requests are welcome, especially from small organizations that try it and find where it doesn't fit.

## License

The text and templates are released under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0). You can use, adapt and share them, including commercially, as long as you credit The Xenessa Project.

Any code added to this kit later will be released under the Apache License 2.0.

© 2026 The Xenessa Project.
