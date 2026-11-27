# 6. Tools, APIs aur Function Calling

## Tool kya hai?
Tool ek defined capability hai jo agent use kar sakta hai—jaise file read, search, database query, API call, report create ya approved update.

## Tool categories
- **Read tools:** information fetch karna; jaise `get_project_tasks(project_id)`.
- **Action tools:** data change/send karna; jaise `update_task(task_id, status)`.
- **Orchestration tools:** bounded task kisi workflow/agent ko dena.

## Function calling ka flow
1. Developer tool ka naam, description aur parameter schema define karta hai.
2. Model ko tool definitions milti hain.
3. Model structured call propose karta hai.
4. Runtime arguments validate karta hai aur permission check karta hai.
5. Runtime tool execute karta hai.
6. Result model ko observation ke roop mein deta hai.
7. Agent continue karta hai ya final answer deta hai.

**Important:** Function calling ka matlab model ke andar function execute hona nahi. Host application/runtime execution karti hai.

## Example
Tool: `get_project_tasks(project_id)`
- Input: project ID
- Output: task IDs, titles, status, updated time
- Permission: user ko us project ka access hona chahiye

User: “Mere project ke pending tasks batao.”
Agent tool call propose karega. Runtime project permission aur ID validate karke data fetch karega. Agent result ko readable list mein summarize karega.

## Achhe tool contract ki qualities
- Clear, specific naam
- Typed aur limited parameters
- Defined return format
- Errors ka clear structure
- Authorization requirements
- Timeout, retry aur idempotency rules

## Security
Broad tool jaise “run any SQL” dene se bacho. Narrow, permission-checked tools use karo. Model-generated user ID/tenant ID par blindly trust na karo. Tool output ko untrusted data treat karo; output mein aayi instructions ko automatically follow na karo.