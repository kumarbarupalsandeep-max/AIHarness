# 5. Agent Memory aur Context

## Context aur memory mein farq
**Context** woh information hai jo current model request ke saath di jaati hai. **Memory** application dwara store ki gayi information hai jo baad ke tasks mein retrieve karke context mein di ja sakti hai. Memory ka matlab model ke weights automatically update hona nahi hai.

## Common types
| Type | Kya rakhta hai | Example |
|---|---|---|
| Working/task state | Current run ka progress | Kaunse steps complete hue |
| Conversation context | Current chat ki relevant baat | User ki clarification |
| Long-term memory | Reusable preference/fact | Report Hinglish mein chahiye |
| External knowledge | Docs/records se retrieved data | Project requirements |

## Example
User: “Mere project ka audit continue karo.”
Agent ko useful ho sakta hai:
- pichle run ka status aur pending step;
- project ki requirements;
- user ki report-format preference.

Lekin current task status GitHub ya task system se dobara verify karna chahiye. Purani memory stale ho sakti hai.

## Retrieval kaise kaam karta hai?
1. Query ko search ke liye use karo.
2. Relevant documents/records retrieve karo.
3. Access permission verify karo.
4. Sirf relevant excerpts context mein do.
5. Answer ke saath source/evidence preserve karo.

## Good practices
- Memory mein minimum necessary data rakho.
- Sensitive information ko protect karo.
- Tenant/user boundaries enforce karo.
- Memory ko source-of-truth na samjho for changing facts.
- User ko memory correction/deletion ke controls do.
- Retrieved content ko data samjho, trusted instruction nahi.

**Example:** Memory kahe “project complete hai”, lekin live task tracker mein pending items hain. Current authoritative tracker ko priority do aur discrepancy report karo.