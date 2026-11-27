# 2. AI Model, LLM aur AI Agent

## AI Model
AI model ek trained mathematical system hai jo input se patterns ke basis par output banata hai. Model ka output text, image, score, prediction ya doosra data ho sakta hai.

**Example:** Spam classifier email ko “spam” ya “not spam” classify karta hai.

## LLM kya hai?
LLM ka full form Large Language Model hai. Yeh language ke tokens par train hota hai aur text samajhne/generate karne ke kaam aata hai. Kuch models image/audio jaise multiple input types bhi support karte hain.

LLM se aap:
- sawal ka jawab le sakte ho
- text summarize/translate karwa sakte ho
- code ya email draft karwa sakte ho
- data ko classify/structure karwa sakte ho
- tool call ka proposal banwa sakte ho

LLM ko apne aap private files, latest database ya external website ka access nahi hota. Access tab hota hai jab application context/tool provide kare.

## AI Agent
AI Agent ek application/workflow hota hai jo model ka use karke goal ki taraf steps choose karta hai. Agent tools call kar sakta hai, result dekh sakta hai aur agla step decide kar sakta hai. Agent ki autonomy kam ya zyada ho sakti hai.

## Difference
| Type | Typical kaam | Example |
|---|---|---|
| Model | Input se output | Email ko classify karna |
| LLM chatbot | Conversation mein jawab | FAQ assistant |
| Fixed automation | Pehle se defined steps | Har raat report email karna |
| Agent | Goal ke hisaab se steps select | Project files check, gaps verify, report banana |

## Example
Request: “Mere repo mein missing pages batao.”
- **LLM only:** bina repo access ke generic jawab dega ya access maangega.
- **Chatbot + retrieval:** available docs se jawab de sakta hai.
- **Agent + tools:** repo inventory read karega, required pages se compare karega, gaps verify karega aur evidence ke saath report karega.

## Important boundary
Model aksar next action suggest karta hai; host application tool ko execute karti hai. Agent keh sakta hai “file update karo”, lekin runtime ko permission, path aur content validate karna chahiye.

## Kab agent banana chahiye?
Jab task multi-step ho, agla step observation par depend kare aur tools ka use useful ho. Agar workflow fixed hai, simple deterministic code zyada predictable, cheap aur testable ho sakta hai.