## 4. Agent architecture and planning

A common high-level flow:

```text
User goal
   ↓
Agent controller / orchestration
   ├── Instructions + context
   ├── Planning
   ├── Memory / retrieval
   └── Tool selection
          ↓
     Runtime + policy checks
          ↓
       Tool execution
          ↓
     Result / observation
          ↓
   Continue, replan, ask user, or stop
          ↓
       Final response
```

### Planning
Planning decomposes a goal into steps and identifies dependencies.

Example goal: “Audit a project and report missing pages.”
1. Read requirements and current page inventory.
2. Compare expected and existing pages.
3. Verify suspected gaps.
4. Classify severity and evidence.
5. Draft report.

Planning styles:
- **Fixed workflow:** predefined steps; predictable and easy to test.
- **Dynamic planning:** next step depends on observations.
- **Replanning:** revise plan after errors or new evidence.
- **Hierarchical planning:** break a large goal into sub-goals.

Use the least complex pattern that meets the task. A deterministic workflow is often preferable for routine operations.
