# 10. Example: Multiple WebApps ke liye Shared Agent Architecture

## Goal
Agar multiple WebApps ek common backend use karte hain, to har app mein alag agent system banane ke bajay shared agent service rakhi ja sakti hai. Domain-specific tools permissions ke saath expose hon.

```text
React WebApps
    ↓ authenticated API
Common Backend / API Gateway
    ↓
Agent Controller / Run Service
 ├─ Model Gateway
 ├─ Task State Store
 ├─ Retrieval / Document Store
 ├─ Tool Registry
 └─ Policy + Approval Checks
    ↓
Authorized domain tools
 ├─ Project/task read
 ├─ File/document read
 ├─ Audit/test
 └─ Approved write
    ↓
Results + audit logs
    ↓
WebApp progress view / final report
```

## Example task
User: “Mere project ke pending tasks check karke report banao.”

1. Backend login verify karta hai.
2. Server user ke allowed projects resolve karta hai.
3. Agent ko limited tools aur relevant context milta hai.
4. Agent read-only task/file tools call karta hai.
5. Runtime har call validate aur log karta hai.
6. Agent evidence aur uncertainty ke saath report banata hai.
7. WebApp progress aur final report show karta hai.
8. Agar task update/push karna ho, woh separate permission-checked action hoga; zaroorat par confirmation li jayegi.

## Architecture decisions
- Frontend ko model/API secrets na do.
- Model ko unrestricted database/repository credentials na do.
- Tenant ID server-side session se resolve karo.
- Tool permissions per user, project aur action check karo.
- Long-running task ke liye durable run state aur progress endpoint rakho.
- Failure, cancellation aur retry states UI mein dikhayo.

## Example API design
- `POST /agent-runs`: approved task start
- `GET /agent-runs/{runId}`: status/progress read
- `POST /agent-runs/{runId}/cancel`: cancel request
- `POST /agent-runs/{runId}/approve`: explicitly approved action continue

Yeh illustrative endpoints hain; actual API design authentication, authorization aur product needs ke mutabiq hoga.