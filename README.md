# AI learning: working with AI agents as a QA engineer

A public notebook for learning how to build, run and test software with AI agents, while doing real work.
The background is test automation (Playwright, Selenium, API testing); the target is QA for AI systems and testing with AI.

The method is "learn on the go": every topic is learned inside a real task, the agent explains what it changed and why,
and each lesson ends up in the right place (a rule, a test, a hook or a skill), not in a separate course.

## What is here

| File | What it holds |
| --- | --- |
| [docs/learning-plan.md](docs/learning-plan.md) | the working protocol for every chat with an agent, the learning loop, tools, and the ordered task list |
| [docs/skills-map.md](docs/skills-map.md) | the skills to learn, in order, with a small practice step and a "done when" check for each |
| [docs/ideas-from-pictures.md](docs/ideas-from-pictures.md) | infographics shared from LinkedIn and X, credited to their authors, with a short verdict: use, study, or skip |

## Principles

1. **Quality, efficiency, practicality** over novelty. A new tool earns its place with a measured number, not a feeling.
2. **Enforce, don't ask.** Rules that must never break become a hook, a CI check or a permission rule, not a stronger prompt.
3. **Evidence before a verdict.** "Done" means a command and its output, plus what was not checked.
4. **People own the decisions.** Agents propose and verify; a person approves spec, plan and merge.
5. **Primary sources first** (vendors, standards, maintained open source), social posts only as leads.

## Status

Started November 2026. Updated as tasks finish. Nothing here is a course to finish; it is a log of what works.

Pictures referenced in the ideas page belong to their authors and are described and credited, not re-published.

## How it is updated

A small script (no AI model) refreshes the marked blocks, such as the job-ad demand counts in the skills map, from the
source notes they come from, and reports which other sources changed since the last sync so a person can decide what moves here.
Every run checks the repo for private details before anything is pushed.

## License

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credited pictures stay with their authors.
