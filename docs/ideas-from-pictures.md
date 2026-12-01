# Ideas from pictures

Infographics seen on LinkedIn and X, read with one filter: **quality, efficiency, practicality**, not novelty.
The images belong to their authors and are not re-published here; each entry credits the author where the picture showed one.

Verdicts: **use** = becomes a small step in this system; **have** = already in place; **study** = learning material only; **skip** = too much for a one-person system, or not relevant.

## Batch 1

| Picture | Author | Verdict | Why |
| --- | --- | --- | --- |
| LLM vs RAG vs AI Agent vs Agentic AI | GenAI.works | have | model routing and a lead agent that hands work to research, build and review agents already exist |
| 3 RAG systems (standard, agentic, graph) | not shown | use (standard only) | a simple local search index over our own docs lets a local model answer from files; graph RAG is skipped |
| Cheat sheet for AI cost optimization | Ananya Ghosh Chowdhury | have + use | have model routing, prompt caching and token budgets; new step: an alert before a limit is overrun. Batch API, distillation and semantic cache skipped |

## Batch 2

| Picture | Author | Verdict | Why |
| --- | --- | --- | --- |
| How to build an AI agent into your product | Paweł Huryn (productcompass.pm) | use | an "agent card" per helper (job, what it sees, tools, what it never does, limits); for each rule, record whether it is enforced in code or only asked in a prompt; restrict and pin tool parameters; OWASP tests |
| Production-ready AI (golden set, eval harness, red team, quality gate) | not shown | use (part) | "every incident becomes a permanent check" and "a failure becomes a test case"; gateway and canary are too much here |
| Agentic system design | GenAI.works | use as a checklist | the trust layer: kill switch, audit log, identity per agent; gateways, Kubernetes, canary and GraphRAG are skipped |
| The mathematics behind transformers | Sivasankar Natarajan | study | background for understanding models |
| Agentic AI Module 1 beginner notes (12 cards: what an agent is, chatbot vs agent, the agent loop, building blocks, the LLM as brain, tools, tool calling, memory, planning, ReAct, RAG) | not shown | study | a good plain-words refresher of the basics |

## Batch 3

| Picture | Author | Verdict | Why |
| --- | --- | --- | --- |
| Architecture of a testing agent | Sreenidhi Rajakrishnan | use | fits the QA-for-AI target directly: bounded actions, evidence before a verdict, people own release decisions. Referenced in the QA framework plan |
| Anatomy of an agent repository | GenAI.works | use as a checklist | compare against our own repo: agent instructions file, golden set, eval gate in CI |
| AI agents roadmap | not shown | study | learning order, cross-checked with the [skills map](skills-map.md) |
| Building an LLM from scratch | not shown | study | background |
| A VC firm's tech stack | Simon Bøttkjær (Evertrace) | skip | not relevant to the target |

## MCP vs API

Topic from a post by Sreenidhi Rajakrishnan. Verdict: **study, and an interview topic**.

- MCP is an AI-facing tool layer on top of existing APIs. It does not replace them.
- Expose few tools, each with a clear description, so the model picks the right one.
- Read/write hints on a tool are hints, not permissions. Real limits live in the server and in the client's permission rules.
- It confirms our approach: restricted tools per agent, enforced outside the prompt.

## What did not make it

Kept out on purpose, for now: gateways, Kubernetes, canary rollouts, GraphRAG, semantic caching, distillation and batch APIs.
They solve problems of scale this setup does not have.
