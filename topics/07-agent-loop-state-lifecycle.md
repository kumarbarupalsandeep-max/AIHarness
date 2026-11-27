# 7. Agent Loop, State aur Execution Lifecycle

## Agent loop
Agent aksar is cycle mein kaam karta hai:

```text
Observe → Decide/Plan → Act → Check result
   ↑                         ↓
   └──── continue/replan ────┘
```

- **Observe:** user request, tool result ya current state dekho.
- **Decide:** next step choose karo.
- **Act:** allowed tool call karo.
- **Check:** result sahi/complete hai ya nahi, verify karo.

## Run kab stop hoga?
Goal complete ho, clarification chahiye ho, policy action block kare, unrecoverable error aaye, ya configured limit hit ho.

## State kya hai?
State task ki durable progress record hai. Ismein run ID, goal, status, completed steps, evidence, pending work aur next action ho sakte hain.

**Example state:**
- Goal: repository pages audit
- Status: in progress
- Completed: page inventory collect
- Evidence: file paths
- Pending: requirements se comparison
- Next: possible gaps verify

## State aur chat text alag rakho
Chat mein “maine inventory le li” likhna durable state ka replacement nahi. Structured state store se resume, audit aur debugging aasaan hoti hai.

## Loop safeguards
- Maximum turns/tool calls
- Timeout aur cost/token budget
- Bounded retries
- Duplicate-call detection
- Output validation
- Cancellation
- Clear failure status

**Example:** Agar tool baar-baar same error de raha hai, agent ko infinite loop mein nahi rehna chahiye. Limited retry ke baad failure explain kare aur available evidence de.