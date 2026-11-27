## 7. Agent loop, state and execution lifecycle

A common loop:

```text
Observe → Decide/Plan → Act → Check result
   ↑                         ↓
   └──── continue/replan ────┘
```

The run ends when the goal is met, the agent asks for clarification, a policy blocks an action, an error cannot be recovered, or a configured limit is reached.

### State
State records where the task is and what has happened.

Example:
- Run ID: unique identifier
- Goal: audit project pages
- Status: in progress
- Completed: inventory collected
- Evidence: source paths and timestamps
- Pending: compare with requirements
- Next action: verify possible gaps

State supports pause/resume, debugging and progress reporting. Keep durable task state separate from the model’s conversational text.

### Loop safeguards
Set maximum turns/tool calls, timeout, token and cost budgets. Detect repeated identical calls, validate outputs, use bounded retries and provide a clear stop/failure state.
