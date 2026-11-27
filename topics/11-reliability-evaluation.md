## 11. Reliability checklist and evaluation

### Before deployment
- [ ] Goal and success criteria are measurable.
- [ ] Workflow can be deterministic where appropriate.
- [ ] Tools have clear schemas and unique descriptions.
- [ ] Inputs/outputs are validated.
- [ ] Authorization is checked on every action.
- [ ] Step, time, token and cost limits exist.
- [ ] Errors, retries and cancellation are handled.
- [ ] State can be inspected and resumed safely.
- [ ] Sensitive data is minimized and redacted in logs.
- [ ] Human approval exists for consequential actions.
- [ ] Tests cover normal, edge and adversarial cases.
- [ ] Evaluation measures task success, factual grounding, tool correctness, safety, latency and cost.

### Evaluation approach
Create a representative test set with expected outcomes. Track:
- Task completion rate
- Correct tool selection and arguments
- Tool success/failure rate
- Evidence/source correctness
- Policy violations
- Human handoff rate
- Latency and cost per completed task

Run evaluations whenever prompts, models, tools or workflows change. A successful demo is not sufficient evidence of production reliability.
