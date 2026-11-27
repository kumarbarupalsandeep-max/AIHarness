## 5. Agent memory and context

Memory is application-managed information made available to the model. It does not imply that model weights are being changed.

| Memory/context type | Purpose | Example |
|---|---|---|
| Working/task state | Current run’s plan and results | Completed steps, next action |
| Conversation context | Current dialogue | User’s clarification |
| Long-term memory | Reusable information across runs | Preferred report format |
| External knowledge | Retrieved source material | Project docs, records, manuals |

### Retrieval basics
A retrieval system can search documents or records, select relevant passages and place them in the model’s context. Retrieval should preserve source references and access permissions.

**Good practice:** Treat remembered preferences as helpful context, but verify volatile facts—such as task status, balances or current code—from the authoritative live source.
