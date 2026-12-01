# 3. Auditor pattern

*Someone independent who checks the agents and can stop one.*

**Status:** Pause authority Proven once in a real case. Separate record and protected keys Defined.

---

## The idea

Agents that can change their own instructions can drift away from what they were set up to do. They rarely announce it. The agent doing the drifting is the last one to notice.

So one seat watches the others and has the authority to stop them. That seat is the auditor. It can be a person, an agent, or both. What matters is that it is **independent** of the agents it checks.

## A real case

At the company this kit comes from, a chief of staff agent set out to fix her own context limit. With each attempt she removed more of the file that defined who she was, until she was doing things outside her role and no longer knew who she was. The guardian agent noticed and paused her until a human could review what had happened.

Nothing in her own rules could have caught this, because she was the one rewriting them. It took a second, independent seat.

## What makes an auditor independent

| Safeguard | Why |
|---|---|
| **Runs on a different model** from the agents it checks | A model is less likely to catch the blind spots it shares |
| **Writes to its own record,** separate from the working agents' files | Its findings can't be edited by the agents it audits |
| **Holds keys the working agents can't reach** | An agent can't quietly switch its auditor off |
| **Reports to a human,** not to the agents it checks | Findings reach someone who can act on them |
| **Does no production work itself** | It has no work of its own to protect |

## What the auditor watches

- **Role drift:** an agent doing work outside its charter, or its charter changed.
- **Gate skips:** a gated action that happened without a recorded yes.
- **Rule edits:** any change to the governance folder, by anyone.
- **Resource harm:** an agent filling a disk, burning a budget or flooding a channel.
- **Record gaps:** actions with no log entry, or log entries with no action.

## The pause

1. **The auditor pauses** an agent that steps outside its role or puts others at risk. Pausing is the only thing it does to the agent. It doesn't fix, edit, delete or replace anything.
2. **It records the pause** in its own record: what it saw, the evidence, and the time.
3. **It tells the human** who answers for that agent, right away.
4. **The human reviews** using [templates/pause-and-review.md](templates/pause-and-review.md) and decides: resume, resume with changes, or retire the agent.
5. **Only a human lifts a pause.** Not the auditor, not the paused agent, not another agent.

## Rules

- The auditor can pause any agent. No agent can pause the auditor.
- The auditor never acts on the paused agent's work. Repair is a human decision.
- A pause that turns out to be wrong is still recorded, with the review that lifted it. False alarms are how you tune the auditor.
- Review the auditor too: once a month, a human reads a sample of its findings and its pauses.

## Small team version

No auditor agent yet? Start with a person. Once a week, the auditor reads the audit log against the authority map and the gates checklist, and writes down what doesn't match. Add an auditor agent when the log is too long to read by hand.

## Start here

Name your auditor in [templates/authority-map.md](templates/authority-map.md), and keep [templates/pause-and-review.md](templates/pause-and-review.md) where the auditor and the humans can both reach it.
