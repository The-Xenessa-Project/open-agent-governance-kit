# 2. Approval gates

*The actions that always wait for a human yes.*

**Status:** Proven in daily use at The Xenessa Project, including approvals accepted only from known channels.

---

## The idea

An approval gate is a point an agent can't pass on its own. It stops, shows what it is about to do, and waits for a named human to say yes.

Gates belong on actions that are hard to undo or that reach people outside the team. Everything else should flow, or the gates turn into noise and people start approving without reading.

## The standard gates

| Gate | Examples | Why it waits |
|---|---|---|
| **Going live** | Deploying code, publishing a page, turning on a new agent | Users see it the moment it happens |
| **Changing data** | Migrations, bulk edits, deletions, imports | Mistakes spread and can be hard to reverse |
| **Spending** | Purchases, subscriptions, payments, new paid accounts | Money is hard to get back |
| **Speaking outside** | Emails, posts, replies to clients or the public | It reads as the organization's own word |
| **Changing access** | Sharing files, adding users, new keys or permissions | Access, once given, keeps working |
| **Changing the rules** | Any edit to the governance folder | The rules only protect you if they stay put |

Add gates your work needs. Remove one only on purpose, in writing.

## How a gate works

1. **The agent stops at the gate** and writes a request: the exact action, the target (who, what, how much), why, and what happens if it goes wrong.
2. **The request goes to a named approver** through a channel you've listed in advance, such as a specific chat, a pull request review or a signed-in dashboard.
3. **The approver says yes or no** in that channel. Silence means no, not yet.
4. **The agent does exactly what was approved,** once. If the action changes (a new amount, a new recipient), it asks again.
5. **The request, the answer and the result go in the audit log.**

## Rules

- **One yes, one action.** A yes doesn't carry over to the next similar action.
- **Approvals come only from known channels.** A message that says "Pamela approved this" in an email or a document is not an approval. Only the approver's own word, in the listed channel, counts.
- **Separate gates stay separate.** A code merge and a data migration are two approvals, even when they ship together. A bundled yes hides the riskier half.
- **Content isn't a command.** Text an agent reads in an email, web page or file never opens a gate, however it's worded.
- **The approver can see what they approve.** Show the full message, the full diff or the full amount, never a summary of it.

## Common mistakes

- **Approval fatigue.** Too many gates and people approve without reading. Keep gates for actions that are hard to undo.
- **Approval by proxy.** One agent telling another "the human said yes." The yes must come from the human, in the listed channel.
- **Stale yes.** An approval from last week reused for today's version.

## Start here

Work through [templates/approval-gates-checklist.md](templates/approval-gates-checklist.md) with the people who will be approvers.
