# 3. LLM Internals: Tokens, Transformer, Training aur Inference

## Tokens aur tokenization
Model text ko seedhe human words ki tarah process nahi karta. Text ko chhote units—tokens—mein convert kiya jata hai. Token ek poora word, word ka part, punctuation ya doosra unit ho sakta hai.

**Example:** “unbelievable” ek token bhi ho sakta hai ya multiple tokens; yeh tokenizer par depend karta hai. Isliye 100 words ka text hamesha 100 tokens nahi hota.

Tokens ka use context limit aur kai services mein cost calculate karne ke liye hota hai.

## Parameters
Parameters model ke learned numerical values hain. Training ke dauran in values ko adjust kiya jata hai taaki model data ke patterns seekhe. Parameters exact facts ki searchable list nahi hote.

**Analogy:** Student ne examples se language patterns seekhe; uske notes mein har sentence ki exact copy zaroori nahi.

## Transformer aur attention
Modern LLMs mein Transformer architecture common hai. Attention mechanism model ko context ke different tokens ke beech relation weigh karne mein madad karta hai.

**Example:** “Ravi ne Mohan ko kitab di kyunki woh…”—“woh” kis ko refer karta hai, context ke relations samajhna zaroori hai. Attention aise relationships process karne mein help karta hai, lekin hamesha sahi interpretation guarantee nahi karta.

## Training vs inference
- **Pretraining:** large dataset se broad language/patterns seekhna.
- **Post-training:** instructions follow karna, preferred behavior ya specific skills improve karna.
- **Inference:** trained model ko user request par run karke output banana.

**Example:** Training mein model ko language patterns sikhaye gaye; inference mein aap poochte ho “is paragraph ka summary do” aur model summary generate karta hai.

## Context window
Context window ek request mein model ke liye available tokens ki limit hoti hai. Ismein input, conversation, retrieved material aur output ka hissa aa sakta hai—exact rules model par depend karte hain.

Bada context matlab yeh nahi ki model har detail ko perfectly yaad/use karega. Relevant information select karna aur token budget manage karna phir bhi zaroori hai.

## Model choose karne ke factors
Task quality, response time, cost, context need, tool-use reliability, privacy, availability aur evaluation results compare karo. Sirf model ka naam ya size dekhkar choose na karo.