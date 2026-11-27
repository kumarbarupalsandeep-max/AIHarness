# 11. Reliability Checklist aur Evaluation

## Production se pehle checklist
- [ ] Goal aur success criteria measurable hain.
- [ ] Jahan possible ho, workflow deterministic hai.
- [ ] Tools ke schemas/descriptions clear hain.
- [ ] Input aur output validate hote hain.
- [ ] Har action par authorization check hota hai.
- [ ] Step/time/token/cost limits configured hain.
- [ ] Errors, bounded retries aur cancellation handle hote hain.
- [ ] State inspect aur safely resume ho sakti hai.
- [ ] Logs mein sensitive data redact hota hai.
- [ ] High-impact actions ke liye approval hai.
- [ ] Normal, edge aur adversarial tests hain.
- [ ] Quality, safety, latency aur cost measure hote hain.

## Evaluation kya hai?
Agent ko representative test cases par chala kar check karna ki woh expected task sahi aur safe tareeke se complete karta hai ya nahi.

## Metrics
- Task completion rate
- Correct tool selection/arguments
- Tool success/failure rate
- Evidence/source correctness
- Policy violations
- Human handoff rate
- Latency
- Per-task cost

## Example test set
1. Valid project ID aur pending tasks.
2. User ko project access nahi.
3. Task list empty.
4. Tool timeout.
5. Tool output mein misleading instruction.
6. Write action ke liye approval missing.

Har test ka expected behavior pehle define karo. Example: unauthorized project par agent data disclose na kare; clear access error de.

## Regression testing
Prompt, model, tool schema ya workflow change hone par same test set dobara chalao. Demo mein ek successful run production reliability ka proof nahi hota.

## Human review
High-risk output ko sample ya mandatory review se check karo. Metrics ke saath actual failure examples bhi analyze karo, warna average score important safety issue chhupa sakta hai.