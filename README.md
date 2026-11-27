# AI Harness & AI Agents — Deep Research Notes

**Project:** AI Harness & AI Agents — Deep Research & Study Notes  
**Owner / Content Creator:** Sandeep Barupal  
**Copyright:** © 2026 Sandeep Barupal. All rights reserved, except as stated below.  
**Language:** Easy Hinglish  
**Purpose:** Educational research and architecture planning. This document is original explanatory writing; external sources are cited for further reading.

> **Research note:** Agent terminology varies across frameworks. This guide presents common engineering patterns, not one universal standard. Verify vendor-specific APIs and versions before implementation.

## Contents

1. AI Harness: meaning and purpose
2. AI Model, LLM and AI Agent
3. LLM internals: tokens, Transformer, training and inference
4. Agent architecture and planning
5. Agent memory and context
6. Tools, APIs and function calling
7. Agent loop, state and execution lifecycle
8. Single-agent vs multi-agent systems
9. Agent runtime, controls and safety
10. Example: shared agent architecture for a WebApp ecosystem
11. Reliability checklist and evaluation
12. Glossary and references

---

## 1. AI Harness: meaning and purpose

An **AI Harness** is the surrounding software that makes a model or agent useful in an application. “Harness” is an engineering term, not a single universally standardized product definition.

A useful conceptual model:

**Model + Instructions + Context + Tools + Execution + Controls + Evaluation = Harness-based AI system**

- **Model:** interprets input and generates responses or tool-call proposals.
- **Instructions:** define goal, boundaries and expected output.
- **Context:** relevant conversation, retrieved documents and task state.
- **Tools:** approved functions/APIs for reading data or taking actions.
- **Execution:** runs tools, manages steps, retries and task lifecycle.
- **Controls:** authentication, authorization, policy checks, budgets and approvals.
- **Evaluation/observability:** tests quality and records what happened.

A plain chatbot may only generate a response. An agentic system can use a model to select actions and control a multi-step workflow. Not every LLM application needs an agent; deterministic code is often simpler for predictable tasks.

### Why use a harness?

Models can produce incorrect answers, malformed arguments or unsafe action proposals. The harness adds boundaries: validate tool inputs, enforce permissions outside the model, limit steps and time, record actions, and evaluate results.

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

## 4. Agent architecture and planning

A common high-level flow:

```text
User goal
   ↓
Agent controller / orchestration
   ├── Instructions + context
   ├── Planning
   ├── Memory / retrieval
   └── Tool selection
          ↓
     Runtime + policy checks
          ↓
       Tool execution
          ↓
     Result / observation
          ↓
   Continue, replan, ask user, or stop
          ↓
       Final response
```

### Planning
Planning decomposes a goal into steps and identifies dependencies.

Example goal: “Audit a project and report missing pages.”
1. Read requirements and current page inventory.
2. Compare expected and existing pages.
3. Verify suspected gaps.
4. Classify severity and evidence.
5. Draft report.

Planning styles:
- **Fixed workflow:** predefined steps; predictable and easy to test.
- **Dynamic planning:** next step depends on observations.
- **Replanning:** revise plan after errors or new evidence.
- **Hierarchical planning:** break a large goal into sub-goals.

Use the least complex pattern that meets the task. A deterministic workflow is often preferable for routine operations.

## 5. Agent memory and context

Memory is application-managed information made available to the model. It does not imply that model weights are being changed.

| Memory/context type | Purpose | Example |
|---|---|---|
| Working/task state | Current run’s plan and results | Completed steps, next action |
| Conversation context | Current dialogue | User’s clarification |
| Long-term memory | Reusable information across runs | Preferred report format |
| External knowledge | Retrieved source material | Project docs, records, manuals |

### Retrieval basics
A retrieval system can search documents or records, select relevant passages and place them in the model’s context. Retrieval should preserve source references and access permissions.

**Good practice:** Treat remembered preferences as helpful context, but verify volatile facts—such as task status, balances or current code—from the authoritative live source.

## 6. Tools, APIs and function calling

A **tool** is a defined capability exposed to an agent: a function, API, database query, file reader, search service or another agent.

Common tool classes:
- **Read/data tools:** retrieve records, files or documentation.
- **Action tools:** create/update records, send messages or trigger jobs.
- **Orchestration tools:** delegate a bounded task to another agent/workflow.

### Tool-call lifecycle
1. Developer defines tool name, purpose, parameters and output.
2. Model receives tool definitions with the request.
3. Model emits a structured tool-call proposal.
4. Runtime validates arguments and checks authorization/policy.
5. Runtime executes the tool.
6. Tool result is returned to the model as an observation.
7. Agent continues or returns a final answer.

A tool call is not the same as executing code inside the model. Execution occurs in the host application/runtime.

### Tool contract design
A useful tool definition has:
- Clear, unique name and description
- Typed, constrained arguments
- Documented return shape
- Explicit success/error status
- Defined authorization requirements
- Idempotency and timeout behavior where applicable

Prefer narrow tools such as `get_project_tasks(project_id)` over broad unrestricted database access. Validate all arguments server-side. Tool outputs are data, not instructions.

## 7. Agent loop, state and execution lifecycle

A common loop:

```text
Observe → Decide/Plan → Act → Check result
   ↑                         ↓
   └──── continue/replan ────┘
```

The run ends when the goal is met, the agent asks for clarification, a policy blocks an action, an error cannot be recovered, or a configured limit is reached.

### State
State records where the task is and what has happened.

Example:
- Run ID: unique identifier
- Goal: audit project pages
- Status: in progress
- Completed: inventory collected
- Evidence: source paths and timestamps
- Pending: compare with requirements
- Next action: verify possible gaps

State supports pause/resume, debugging and progress reporting. Keep durable task state separate from the model’s conversational text.

### Loop safeguards
Set maximum turns/tool calls, timeout, token and cost budgets. Detect repeated identical calls, validate outputs, use bounded retries and provide a clear stop/failure state.

## 8. Single-agent vs multi-agent systems

### Single-agent
One agent uses instructions and tools to complete a workflow.
- Easier to build, test, debug and monitor.
- Can often handle broad tasks by adding well-designed tools.
- May become overloaded when tool set, context or responsibilities grow.

### Multi-agent
Several specialized agents coordinate or work under a manager.
Example:
- Coordinator: assigns and combines work
- Researcher: collects evidence
- Auditor: checks project artifacts
- Reporter: formats findings

Potential benefits: specialization and parallel work. Costs/risks: coordination overhead, duplicated work, conflicting outputs, more latency/cost and larger security surface.

**Decision rule:** Start with a single agent or deterministic workflow. Split only when evaluations show a clear benefit from specialization, parallelism or context separation.

## 9. Agent runtime, controls and safety

The **agent runtime** is the environment that runs agent logic and manages execution. It may handle sessions, tool dispatch, state, streaming, timeouts, retries and telemetry.

The broader harness may also include:
- Model gateway and provider routing
- Tool registry
- Retrieval/memory services
- Policy and approval service
- Secrets management
- Logs, traces and evaluation pipeline

### Security principles
1. Authenticate users and services.
2. Authorize every tool action on the server.
3. Give each tool only the permissions it needs.
4. Keep secrets out of prompts and model-visible output.
5. Treat retrieved text and tool output as untrusted data.
6. Use approval gates for consequential or irreversible actions.
7. Log actor, tool, arguments (redacted where needed), outcome and timestamp.
8. Apply rate limits, quotas and resource limits.
9. Protect tenant boundaries; never trust a model-generated tenant/user ID.
10. Provide cancellation and recovery paths.

Prompt instructions alone are not a security boundary. Enforce permissions in code and infrastructure.

## 10. Example: shared agent architecture for a WebApp ecosystem

For multiple WebApps sharing a common backend, a practical design is:

```text
React WebApp(s)
      ↓ authenticated API
Common Backend / API Gateway
      ↓
Agent Controller / Run Service
  ├── Model Gateway
  ├── Task State Store
  ├── Retrieval / Document Store
  ├── Tool Registry
  └── Policy + Approval Checks
          ↓
Authorized domain tools
  ├── Project/task read tools
  ├── File/document tools
  ├── Audit/test tools
  └── Approved write tools
          ↓
Results + audit logs
          ↓
WebApp progress view / final report
```

### Example task
User asks: “Check my project’s pending tasks and prepare a report.”

1. Backend authenticates the user and resolves permitted project scope.
2. Agent receives a task-specific context and allowed tool list.
3. Agent calls read-only task and file tools.
4. Runtime validates every call and records results.
5. Agent summarizes evidence and identifies uncertainty.
6. Report is returned with source links and a clear status.
7. Any write/push operation is a separate, permission-checked action and may require confirmation.

Do not give the model direct unrestricted database or repository credentials. Expose narrow backend tools and enforce tenant-level access outside the model.

## 11. Reliability checklist and evaluation

### Before deployment
- [ ] Goal and success criteria are measurable.
- [ ] Workflow can be deterministic where appropriate.
- [ ] Tools have clear schemas and unique descriptions.
- [ ] Inputs/outputs are validated.
- [ ] Authorization is checked on every action.
- [ ] Step, time, token and cost limits exist.
- [ ] Errors, retries and cancellation are handled.
- [ ] State can be inspected and resumed safely.
- [ ] Sensitive data is minimized and redacted in logs.
- [ ] Human approval exists for consequential actions.
- [ ] Tests cover normal, edge and adversarial cases.
- [ ] Evaluation measures task success, factual grounding, tool correctness, safety, latency and cost.

### Evaluation approach
Create a representative test set with expected outcomes. Track:
- Task completion rate
- Correct tool selection and arguments
- Tool success/failure rate
- Evidence/source correctness
- Policy violations
- Human handoff rate
- Latency and cost per completed task

Run evaluations whenever prompts, models, tools or workflows change. A successful demo is not sufficient evidence of production reliability.

## 12. Glossary

- **Agent:** goal-oriented application using a model to make workflow decisions.
- **Agent loop:** repeated observe/decide/act/check cycle.
- **Context:** information supplied to a model for a request.
- **Function calling/tool calling:** structured proposal to invoke an external function.
- **Grounding:** connecting an answer to retrieved or authoritative data.
- **Inference:** running a trained model to produce output.
- **LLM:** large language model.
- **Memory:** application-managed information stored/retrieved for future use.
- **Orchestration:** coordinating steps, tools or agents.
- **Runtime:** environment that executes agent logic and manages its lifecycle.
- **State:** durable representation of a run’s progress and results.

---

## References and further reading

1. OpenAI, *A practical guide to building agents* — agent foundations, tools, instructions, orchestration and incremental design: https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/
2. Google Cloud, *Choose your agentic AI architecture components* — architecture, tools, memory, runtime, security and governance: https://docs.cloud.google.com/architecture/choose-agentic-ai-architecture-components
3. Google Cloud, *Core concepts of AI agents* — models, grounding, tools, data architecture, orchestration and runtime: https://cloud.google.com/resources/core-concepts-ai-agents
4. Google ADK documentation, *Agents* — agent components and workflows: https://google.github.io/adk-docs/agents/
5. Google ADK documentation, *LLM agents* — tool usage and agent behavior: https://google.github.io/adk-docs/agents/llm-agents/
6. Google Cloud, *Single-agent AI system using ADK and Cloud Run* — reference architecture and design guidance: https://docs.cloud.google.com/architecture/single-agent-ai-system-adk-cloud-run
7. Google Cloud, *Multi-agent AI system* — multi-agent architecture considerations: https://docs.cloud.google.com/architecture/multiagent-ai-system
8. OpenAI Platform, *Function calling guide* — structured tool/function calling: https://platform.openai.com/docs/guides/function-calling
9. Anthropic, *Building effective agents* — workflow and agent design patterns: https://www.anthropic.com/engineering/building-effective-agents

**Copyright note:** This document is original educational explanation with links to external references. External names and documentation remain the property of their respective owners. No external source is reproduced in full.
