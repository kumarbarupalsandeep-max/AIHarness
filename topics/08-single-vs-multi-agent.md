## 8. Single-agent vs multi-agent systems

### Single-agent
One agent uses instructions and tools to complete a workflow.
- Easier to build, test, debug and monitor.
- Can often handle broad tasks by adding well-designed tools.
- May become overloaded when tool set, context or responsibilities grow.

### Multi-agent
Several specialized agents coordinate or work under a manager.
Example:
- Coordinator: assigns and combines work
- Researcher: collects evidence
- Auditor: checks project artifacts
- Reporter: formats findings

Potential benefits: specialization and parallel work. Costs/risks: coordination overhead, duplicated work, conflicting outputs, more latency/cost and larger security surface.

**Decision rule:** Start with a single agent or deterministic workflow. Split only when evaluations show a clear benefit from specialization, parallelism or context separation.
