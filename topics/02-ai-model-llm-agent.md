## 2. AI Model, LLM and AI Agent

### AI Model
A trained mathematical system that maps input to output. A language model predicts or generates token sequences based on learned patterns.

### LLM
A large language model trained on text and sometimes other modalities. It can summarize, classify, answer, draft, reason and propose tool calls. It does not automatically have access to private files, current databases or external applications.

### AI Agent
An application that uses a model to pursue a goal through a workflow, often by selecting tools, observing results and deciding what to do next. Definitions differ; autonomy is a spectrum.

| System | Typical behavior |
|---|---|
| Single-turn LLM | Input → generated response |
| Chatbot | Maintains conversation context; may not act |
| Workflow automation | Executes predefined steps and rules |
| Agent | Uses model-driven decisions to progress toward a goal with tools and stopping conditions |

**Key distinction:** The model proposes/chooses; application code and runtime perform actions and enforce permissions.
