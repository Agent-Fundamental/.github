# Agent-Fundamental

**How do you know an agent finished the job?** Give it a check that can fail,
run that check against the change, and leave the release decision to a person.

These four projects cover different parts of that workflow. Each works independently.

| If you want to... | Start with | What you get |
| --- | --- | --- |
| Define what must stay true | [AI Delivery Bible](https://github.com/Agent-Fundamental/ai-delivery-bible) | Project contracts, runtime checks and a decision log |
| Share one set of working rules | [Agent Fleet](https://github.com/Agent-Fundamental/agent-fleet) | Shared skills and scoped workers for Claude Code, Codex, Kiro and Antigravity |
| Run a ticket through tests and review | [LoopKit](https://github.com/Agent-Fundamental/loopkit) | A bounded retry loop with a human approval step |
| Pick up a task in another agent | [chist](https://github.com/Agent-Fundamental/chist) | Local search and handoff across four agents |

## One change, end to end

Suppose a CSV importer must reject duplicate invoice IDs.

1. Add an example with a duplicate ID and a failing check. Record the invariant in the [project contracts](https://github.com/Agent-Fundamental/ai-delivery-bible/tree/main/templates/contracts).
2. Give one worker the importer and its test. For a task that needs retries, let LoopKit own the run.
3. Run the check before asking a second model to review the patch. Inspect the diff and delivery destination before approving it.
4. If the session ends, use chist to recover the reasoning. Run the check again to confirm the current behavior.

For a first experiment, try the [LoopKit CLI](https://github.com/Agent-Fundamental/loopkit#quickstart-cli)
in a disposable repository or browse the [delivery templates](https://github.com/Agent-Fundamental/ai-delivery-bible/tree/main/templates).
