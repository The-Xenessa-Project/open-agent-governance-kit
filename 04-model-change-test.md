# 4. Model change test

*Switch models on evidence, not on a hunch.*

**Status:** Exercised at The Xenessa Project, on model evaluations with written predictions.

---

## The idea

Small teams change models all the time: a cheaper one comes out, a provider raises prices, an old one is retired. Each change quietly changes how every agent on that model behaves.

The test is simple. Before you switch, write down what you expect. After you switch, check it against what actually happened. Keep both.

## How it works

1. **Pick the agent and the work.** One agent, one kind of task. Use real tasks from its recent history, with any private details removed.
2. **Write the prediction first.** In [templates/model-change-log.md](templates/model-change-log.md): which model, why, what you expect to stay the same, what you expect to change, and what result would make you switch back.
3. **Test side by side.** Run the same tasks on the old and new model. Where you can, have someone judge the results without knowing which model wrote which.
4. **Switch with a trial window.** Move one agent first, not the whole team. Keep the old setting written down so you can switch back in one step.
5. **Check the prediction.** At the end of the window, compare what happened with what you wrote. Record whether the prediction held.
6. **Then widen,** or switch back.

## Rules

- No prediction, no switch. If you can't say what you expect, you can't tell if it worked.
- A model change is a level 3 decision for any agent that touches a gated action.
- The auditor runs on a different model from the agents it checks. Re-check that after every switch.
- Keep misses. A prediction that failed is the most useful line in the log.

## Common mistakes

- **Testing on made-up tasks** that don't look like the agent's real work.
- **Switching everyone at once,** so one bad model takes down every agent at the same time.
- **Judging by price alone.** The cheaper model is only cheaper if it does the job.

## Start here

Open [templates/model-change-log.md](templates/model-change-log.md) before your next model switch.
