# 4. Agent Architecture aur Planning

## Basic architecture
Agent mein aam taur par user goal, controller/orchestrator, instructions/context, planning, tools, runtime checks, observations aur final response hote hain.

```text
User goal
  ↓
Controller / Orchestrator
  ├─ Instructions + context
  ├─ Plan
  ├─ Memory/retrieval
  └─ Tool selection
        ↓
Runtime + permission checks
        ↓
Tool execute → Result/observation
        ↓
Continue / replan / ask / stop
        ↓
Final response
```

## Planning kya hai?
Planning ka matlab bade goal ko manageable steps mein todna, dependencies samajhna aur har step ka expected result define karna.

**Example goal:** “WebApp mein missing pages audit karo.”
1. Requirements/documentation read karo.
2. Existing pages ki inventory lo.
3. Expected aur existing pages compare karo.
4. Possible gaps ko dobara verify karo.
5. Evidence aur severity note karo.
6. Report banao.

## Planning ke patterns
- **Fixed workflow:** steps pehle se known. Example: form validate → save → confirmation.
- **Dynamic planning:** next step result dekhkar choose hota hai.
- **Replanning:** error ya nayi information ke baad plan badalna.
- **Hierarchical planning:** large goal ko sub-goals mein divide karna.

## Kaunsa pattern use karein?
Simple predictable task ke liye fixed workflow. Uncertain, multi-step task ke liye dynamic planning. Pehle simplest approach try karo; complexity tab badhao jab testing se benefit dikhe.

## Failure handling example
Agar repo-read tool timeout ho:
- limited retry karo;
- same call endlessly repeat na karo;
- failure state log karo;
- zaroorat par user ko batao ki report incomplete hai.

Plan ko guarantee nahi samajhna. Har step ke result ko verify karna zaroori hai.