# Skills map

The aim is not "vibe coding". It is precise use of AI chat, plus enough understanding of the lower-level
mechanics to stay sharp: knowing *why* an agent behaves the way it does, not only *that* it works.

Every skill has four parts:

- **Why employers ask**: demand from job ads (block below, refreshed by a script) or the role it serves.
- **How it actually works**: the mechanism underneath, in a few lines.
- **Exercise**: one small hands-on step inside a real task.
- **Done when**: a check that shows the skill is there.

Status tags: **proven** (primary sources plus practice), **depends** (useful in some setups), **hype** (watch only).

## Demand

<!-- sync:demand -->
Generated 2026-12-01 by a script from two job-ad scans; counts are keyword matches, not a survey.

**Worldwide / remote AI roles** (357 ads, scan of 2026-11-30): agents 179, Python 133, AWS 80, TypeScript 68, Anthropic/Claude 51, SQL 44, Kubernetes 42, MCP 34, Azure 34, GCP 30, Docker 29, RAG 27, OpenAI API 24, PyTorch 22, evals 21, Rust 20, Java 18, fine-tuning 17, LLMOps/MLOps 13, prompt engineering 13.

**One local market, QA and AI roles** (329 ads, 2026-12-01; job titles and role tags only, so counts are small):python 101, ci/cd 51, azure 48, llm 39, typescript 27, agent 27, kubernetes 24, rag 23, docker 22, machine learning 22, langchain 21, aws 20, playwright 17, langgraph 15, claude 12, selenium 11, openai 10, appium 9, postman 9, jenkins 9, pytest 7, mcp 7, cypress 2.
<!-- /sync:demand -->

Reading: Python, CI/CD and one cloud are table stakes. LLM, RAG, agents and MCP are the growth area. Playwright stays the core test tool. Evals and test automation show up explicitly in AI roles.

---

## A. Precise use of chat

| Skill | Why employers ask | How it actually works | Exercise | Done when |
| --- | --- | --- | --- | --- |
| Plan first, then code (explore, spec, plan, implement, verify) | agent roles ask for reliable delivery, not demos | the model has no memory between turns except what is in context; a written plan is external memory that survives a new session | next feature: "Plan first", approve the plan, implement in a new session | the plan file exists and the code matches it |
| Context engineering | every agent role; cost and quality both depend on it | the model sees one token window; old turns, tool output and files compete for it; quality falls as the window fills | run "show runtime" before and after `/clear` on one long task | you can say what is in context and why |
| Give the agent a check | proven (vendor best practices) | the agent loops until a tool result says success; without a test or command it stops on "looks right" | add a test command to the next prompt | the agent ran the check and showed output |
| Prompting with examples and constraints | prompt engineering appears in AI ads | the model continues patterns; one good example beats three paragraphs of rules | rewrite one prompt as "example in, example out" | fewer retries on the same task |
| Reviewing AI output (no cognitive surrender) | code review is in every senior ad | models produce fluent text with no internal "I am unsure" signal; plausibility is not correctness | after each change, explain it back in 5 points before accepting | you can explain every changed line |

## B. How it works underneath

| Skill | Why employers ask | How it actually works | Exercise | Done when |
| --- | --- | --- | --- | --- |
| Tokens and tokenization | cost, limits and odd failures (counting, spelling) come from here | text is split into sub-word pieces; the model predicts the next piece, not the next word | tokenize 5 sentences, compare counts in two languages | you can predict roughly how many tokens a file costs |
| Transformers and attention | fine-tuning, LLMOps and research roles | each token looks at every earlier token with learned weights (attention); cost grows with the square of the length | follow one worked attention example by hand (Q, K, V) | you can draw the data flow of one layer |
| Sampling (temperature, top-p) and determinism | evals and flaky AI tests depend on it | the model outputs probabilities; sampling picks one; temperature flattens or sharpens the curve | run one prompt 10 times at two temperatures, compare | you can explain why a test of AI output is flaky |
| KV cache and prompt caching | serving and cost roles | earlier tokens' keys and values are stored so they are not recomputed; a fixed prefix can be reused across calls | measure time to first token with and without a cached prefix | two numbers |
| Quantization and local serving (llama.cpp, vLLM) | LLMOps/MLOps, vLLM appear in ads | weights stored in fewer bits trade a little quality for memory; the server batches requests into slots | serve one small model locally, change one setting, measure tokens per second | before/after numbers |
| Tool calling | agents and MCP are top terms | the model emits structured text naming a tool and arguments; the client runs it and feeds the result back | write one tool by hand with a JSON schema, call it in a loop | the loop works without a framework |
| Embeddings and retrieval | RAG and vector DB in ads | text becomes a vector; similar meaning lands close; retrieval is nearest-neighbour search before generation | embed 20 paragraphs, search 5 questions, check the top hit | hit rate measured |

## C. QA test automation

| Skill | Why employers ask | How it actually works | Exercise | Done when |
| --- | --- | --- | --- | --- |
| Playwright (TypeScript) framework design | core test tool in local QA ads | auto-waiting locators, isolated browser contexts per test, fixtures for setup | one page object + one fixture + one API setup call | the suite runs in CI |
| API testing | Postman and API skills in QA ads | contract of request and response; status, schema, side effects | schema-validate one endpoint | the test fails on a changed field |
| CI/CD | second-highest term locally | a pipeline runs the same commands on every change; the gate blocks a merge on red | add lint, test and build to one repo | a demo PR goes red, then green |
| Flaky test triage | stability of any suite | timing, shared state and order dependence; measure before fixing | run one suspect test 20 times | flake % recorded, root cause named |
| Mutation and property-based testing | proven | mutants change code; a good suite kills them; properties test rules over random inputs | mutation tool on one module | % of mutants killed |
| Contract tests | depends (service teams) | consumer writes expectations; provider verifies them before deploy | check one field a consumer depends on | the contract fails on change |
| Testing with AI agents (Playwright Test Agents, Playwright MCP) | direct fit for QA + AI | the agent drives a real browser through accessibility snapshots, then writes a test you review | let an agent write one E2E test, review and fix it | the test passes in CI and you can defend each step |

## D. Testing AI systems

| Skill | Why employers ask | How it actually works | Exercise | Done when |
| --- | --- | --- | --- | --- |
| Error analysis before evals | proven (Hamel Husain) | you cannot write a grader for a failure you have not seen; read outputs, group failures | 30 real outputs, one sentence each, group them | a table of failure categories with counts |
| Eval sets and graders | evals in AI ads | 20-50 cases from real failures; code graders first, model graders second; pass^k for agents | build 20 cases for one LLM step, run in CI | an eval blocks a regression |
| Calibrated LLM-as-judge | proven | a judge is itself a model; measure its agreement with your own labels before trusting it | label 20, let a local model judge | agreement % logged; under 85% means fix the rule |
| Structured outputs | proven | a JSON schema constrains or validates output; invalid means FAIL, not "probably fine" | wrap one call in Pydantic or Zod | the test fails on any mismatch |
| RAG evaluation | RAG in ads | retrieval and generation fail differently; score them separately | 5 questions with the right passage marked | two numbers |
| Red teaming and security | OWASP LLM Top 10, MITRE ATLAS | prompt injection works because instructions and data share one channel | promptfoo or garak, one probe family against a local endpoint | findings listed and triaged |
| Replay tests with recorded answers | proven | record a model answer once, test against it offline | record one answer, CI runs without network | CI green offline |

## E. Specifications: spec-driven and not

| Skill | Why employers ask | How it actually works | Exercise | Done when |
| --- | --- | --- | --- | --- |
| Spec-driven development (OpenSpec, Spec Kit) | proven for agent work; Thoughtworks Radar "assess" | the spec is the contract the agent and the reviewer check against; change proposals keep history | one feature through propose, apply, archive | one archived change |
| Spec as test (Given/When/Then) | BDD in QA roles | each criterion becomes an executable check | one criterion, a test that fails without the code | red, then green |
| Test-first with an agent (red/green TDD) | proven | a failing test is an unambiguous goal for the agent loop | "use red/green TDD" in the next prompt | the test is seen failing first |
| Non-spec approaches: prototype first, exploratory testing | depends | when the problem is unclear, a throwaway prototype is cheaper than a spec | timebox one spike, then write the spec from what you learned | spike deleted, spec written |
| Choosing the approach | senior judgement | size and clarity decide: small and clear = do it; large or unclear = full cycle | classify the next 5 tasks before starting | a short note per task |

## F. Diagrams, design and architecture

| Skill | Why employers ask | How it actually works | Exercise | Done when |
| --- | --- | --- | --- | --- |
| Diagrams as code (Mermaid, C4) | architecture in senior ads | text diagrams live in the repo, diff in review, and agents can read and update them | C4 context + container diagram of one project | rendered in the README |
| Sequence diagrams for agent flows | agent design | shows who calls whom and where a person approves | draw one agent loop with tools and a review gate | a reviewer understands it without explanation |
| Architecture decision records | proven | one short file per decision: context, options, choice, consequences | write one ADR for a real decision | the ADR is linked from the code |
| Agent architecture patterns | agents in ads | workflows (fixed steps) vs agents (model picks steps); one agent vs several | design one feature both ways, pick one with reasons | a written trade-off |
| Testing-agent architecture | QA + AI | bounded actions, evidence before a verdict, people own release decisions | map one test agent to that shape | the gaps are listed |

## G. Agent engineering

| Skill | Why employers ask | How it actually works | Exercise | Done when |
| --- | --- | --- | --- | --- |
| MCP servers | MCP is a frequent term | an AI-facing layer over existing APIs; a few clearly described tools; hints are not permissions | build one small MCP server with two tools | an agent uses it correctly |
| Hooks and permissions | proven | deterministic code runs around each tool call; it can block what a prompt can only ask for | a hook that blocks force-push | the hook blocks it |
| Multi-agent with a verifier | multi-agent in ads | several contexts cost several times the tokens; a clean reviewer catches what the author missed | one task with a separate reviewer | cost and found defects recorded |
| Agent security (Rule of Two) | security in AI roles | an agent with private data, untrusted input and outside actions at once can be turned against you | a table per agent: which two of three it has | the table exists |
| Third-party skills and MCP hygiene | proven | a skill or server is code you run; read it, pin it, allow-list it | allow list for one project | the list exists |

## H. Operations and cost

| Skill | Why employers ask | How it actually works | Exercise | Done when |
| --- | --- | --- | --- | --- |
| Docker | frequent term | an image packs code and dependencies; a container runs it isolated | containerize one small app | runs the same on two machines |
| Kubernetes and cloud | frequent term (Azure, AWS, GCP) | scheduling containers across machines; needed at scale, not for one person | deploy one container to a managed service | reachable URL, then torn down |
| Tracing and observability | LLMOps in ads | each model and tool call becomes a span with time, tokens and cost | trace one agent task locally (Langfuse or Phoenix) | one trace on screen |
| Cost per task | proven | tokens in and out times price, plus retries | log tokens and time per task for a week | a weekly table |
| Sandboxing | proven model | agent code runs with limited files and network | one task in a container without network | runs isolated |

---

Watch only: autonomous overnight loops (until hooks and CI are in place), gateways, canary rollouts and GraphRAG at one-person scale.
