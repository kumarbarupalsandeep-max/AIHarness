# 8. Single-Agent vs Multi-Agent Systems

## Single-agent
Ek agent instructions aur tools ke saath poora workflow karta hai.

**Faayde:** banana, test karna aur debug karna relatively simple; coordination overhead kam.

**Limitations:** bahut saare tools ya unrelated responsibilities hone par context aur decision-making complex ho sakti hai.

## Multi-agent
Multiple specialized agents ek manager/coordinator ke through kaam karte hain.

Example roles:
- Coordinator: tasks divide aur results combine kare
- Researcher: sources collect kare
- Auditor: artifacts verify kare
- Reporter: final output format kare

## Example: Software audit
Single-agent flow: repo read → requirements compare → gaps verify → report.
Multi-agent flow: researcher docs read kare, auditor repo inspect kare, coordinator findings reconcile kare, reporter report banaye.

Multi-agent tab useful ho sakta hai jab tasks independent parallel ho sakte hain, specialization measurable benefit de, ya context alag rakhna useful ho.

## Costs/risks
Extra latency/cost, duplicate work, agents ke conflicting conclusions, coordination bugs aur bigger security surface.

## Decision rule
Pehle deterministic workflow ya single-agent se start karo. Multi-agent tab banao jab evaluation se clear improvement prove ho. Sirf “advanced” dikhne ke liye agents ki tadaad na badhao.

## Output reconciliation
Har agent se evidence, confidence/uncertainty aur structured result lo. Coordinator conflicts ko resolve kare; unsupported claims ko final report mein fact ke roop mein na likhe.