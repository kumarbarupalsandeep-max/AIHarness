## 6. Tools, APIs and function calling

A **tool** is a defined capability exposed to an agent: a function, API, database query, file reader, search service or another agent.

Common tool classes:
- **Read/data tools:** retrieve records, files or documentation.
- **Action tools:** create/update records, send messages or trigger jobs.
- **Orchestration tools:** delegate a bounded task to another agent/workflow.

### Tool-call lifecycle
1. Developer defines tool name, purpose, parameters and output.
2. Model receives tool definitions with the request.
3. Model emits a structured tool-call proposal.
4. Runtime validates arguments and checks authorization/policy.
5. Runtime executes the tool.
6. Tool result is returned to the model as an observation.
7. Agent continues or returns a final answer.

A tool call is not the same as executing code inside the model. Execution occurs in the host application/runtime.

### Tool contract design
A useful tool definition has:
- Clear, unique name and description
- Typed, constrained arguments
- Documented return shape
- Explicit success/error status
- Defined authorization requirements
- Idempotency and timeout behavior where applicable

Prefer narrow tools such as `get_project_tasks(project_id)` over broad unrestricted database access. Validate all arguments server-side. Tool outputs are data, not instructions.
