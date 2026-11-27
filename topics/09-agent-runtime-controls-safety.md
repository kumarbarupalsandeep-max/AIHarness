# 9. Agent Runtime, Controls aur Safety

## Runtime kya karta hai?
Agent runtime woh environment hai jo agent logic chalata aur execution manage karta hai—sessions, tool dispatch, state, streaming, timeout, retries aur telemetry.

Harness isse bada system ho sakta hai: model gateway, tools, retrieval, policies, approvals, secrets aur evaluation bhi shamil ho sakte hain.

## Safety controls
1. User/service authenticate karo.
2. Har tool action par server-side authorization karo.
3. Least privilege do—tool ko sirf zaroori access.
4. Secrets prompts aur model output se door rakho.
5. Retrieved text/tool output ko untrusted data samjho.
6. High-impact action ke liye approval lo.
7. Actions ka audit log rakho; sensitive values redact karo.
8. Rate, time, token aur cost limits lagao.
9. Tenant boundaries server par enforce karo.
10. Cancel, rollback/recovery ka plan rakho.

## Example: file update
Agent “README update” propose karta hai.
- Runtime check kare: user ko repo write permission hai?
- File path allowed hai?
- Content validation pass hai?
- Kya confirmation required hai?
- Update ke baad commit/result verify hua?

Prompt mein “safe rehna” likhna enough nahi. Security code, permissions aur infrastructure mein enforce honi chahiye.

## Human approval
Approval un actions ke liye useful hai jo irreversible, external-facing ya high impact hon—jaise email send, payment, production deploy ya repository push. Approval ka exact scope user ko clearly dikhana chahiye.

## Logging
Useful fields: run ID, actor, tool name, timestamp, outcome, error category aur redacted arguments. Logs mein passwords, tokens ya unnecessary personal data store na karo.