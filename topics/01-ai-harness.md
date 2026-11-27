# 1. AI Harness: Meaning, Kaam aur Example

## AI Harness kya hota hai?
AI Harness woh software layer hai jo AI model ko real application mein safely aur useful tareeke se kaam karne layak banati hai. Sirf model se jawab generate karwana aur poora task karwana alag baat hai. Harness instructions, context, tools, execution, permissions, state aur testing ko manage karta hai.

**Simple analogy:** AI model ek skilled worker jaisa hai; harness uska workspace, tools, rules, checklist aur supervisor hai.

## Main parts
- **Model:** user ki request samajhta hai aur response ya tool-call propose karta hai.
- **Instructions:** goal, role, boundaries aur output format batati hain.
- **Context:** kaam ke liye zaroori chat, files, records aur current state.
- **Tools:** allowed functions/API, jaise task list read karna ya report banana.
- **Runtime/Executor:** tool call chalata, result wapas deta aur steps manage karta hai.
- **Controls:** login, permissions, approvals, rate/cost limits.
- **Evaluation/Logs:** quality check aur record ke liye.

## Example: Project task audit
User: “Mere project ke pending tasks check karke report banao.”
1. Harness user ki identity verify karta hai.
2. Project ke liye user ki permission check hoti hai.
3. Agent ko task-read tool diya jata hai.
4. Agent pending tasks fetch karne ko kehta hai.
5. Runtime tool chalata hai aur result deta hai.
6. Agent evidence ke basis par report banata hai.
7. Harness report aur source details dikhata hai.

Model ko direct database password dena safe nahi. Use restricted tool dena chahiye, jaise `get_tasks(project_id)`.

## Conceptual formula
**Model + Instructions + Context + Tools + Runtime + Controls + Evaluation = Harness-based AI system**

Yeh official mathematical formula nahi, samajhne ke liye conceptual model hai.

## Kab harness zaroori hai?
Jab AI ko files read karni hon, API use karni ho, multi-step task chalana ho, ya actions par permission/approval chahiye ho. Simple FAQ ke liye poora agent harness zaroori nahi bhi ho sakta.

## Common mistakes
- Model ke output ko bina validate kiye action maan lena.
- Prompt ko security boundary samajhna.
- Unlimited tool calls/retries chhod dena.
- Logs mein secrets rakhna.
- Har problem ke liye multi-agent banana.

**Yaad rakho:** Model suggestion de sakta hai; actual action aur permission check application/runtime ke control mein hone chahiye.