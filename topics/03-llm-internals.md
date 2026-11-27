## 3. LLM internals

### Tokens and tokenization
Text is converted into token IDs. A token can be a word, word fragment, punctuation or other unit. Token count is not the same as word count. Context limits and usage costs are commonly measured in tokens.

### Parameters
Learned numerical values adjusted during training. Parameters encode patterns; they are not a searchable database of exact facts.

### Transformer and attention
Many modern LLMs use Transformer architecture. Attention lets the model weigh relationships among tokens in the available context. It supports contextual processing but does not guarantee factual correctness.

### Training and inference
- **Pretraining:** learns broad statistical patterns from training data.
- **Post-training:** may improve instruction following, preference alignment or task behavior.
- **Inference:** uses the trained model to generate outputs for a request.

### Context window
The amount of input/output context a model can process in one request. A larger context window does not mean every detail will be used correctly. Applications should retrieve and supply relevant information, manage token budgets and avoid dumping unnecessary data.

### Model selection
Choose based on measured task quality, latency, cost, context needs, tool-use reliability, privacy and availability. Establish an evaluation baseline before replacing a stronger model with a cheaper one.
