## 10. Example: shared agent architecture for a WebApp ecosystem

For multiple WebApps sharing a common backend, a practical design is:

```text
React WebApp(s)
      ↓ authenticated API
Common Backend / API Gateway
      ↓
Agent Controller / Run Service
  ├── Model Gateway
  ├── Task State Store
  ├── Retrieval / Document Store
  ├── Tool Registry
  └── Policy + Approval Checks
          ↓
Authorized domain tools
  ├── Project/task read tools
  ├── File/document tools
  ├── Audit/test tools
  └── Approved write tools
          ↓
Results + audit logs
          ↓
WebApp progress view / final report
```

### Example task
User asks: “Check my project’s pending tasks and prepare a report.”

1. Backend authenticates the user and resolves permitted project scope.
2. Agent receives a task-specific context and allowed tool list.
3. Agent calls read-only task and file tools.
4. Runtime validates every call and records results.
5. Agent summarizes evidence and identifies uncertainty.
6. Report is returned with source links and a clear status.
7. Any write/push operation is a separate, permission-checked action and may require confirmation.

Do not give the model direct unrestricted database or repository credentials. Expose narrow backend tools and enforce tenant-level access outside the model.
