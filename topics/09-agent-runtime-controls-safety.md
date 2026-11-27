## 9. Agent runtime, controls and safety

The **agent runtime** is the environment that runs agent logic and manages execution. It may handle sessions, tool dispatch, state, streaming, timeouts, retries and telemetry.

The broader harness may also include:
- Model gateway and provider routing
- Tool registry
- Retrieval/memory services
- Policy and approval service
- Secrets management
- Logs, traces and evaluation pipeline

### Security principles
1. Authenticate users and services.
2. Authorize every tool action on the server.
3. Give each tool only the permissions it needs.
4. Keep secrets out of prompts and model-visible output.
5. Treat retrieved text and tool output as untrusted data.
6. Use approval gates for consequential or irreversible actions.
7. Log actor, tool, arguments (redacted where needed), outcome and timestamp.
8. Apply rate limits, quotas and resource limits.
9. Protect tenant boundaries; never trust a model-generated tenant/user ID.
10. Provide cancellation and recovery paths.

Prompt instructions alone are not a security boundary. Enforce permissions in code and infrastructure.
