---
name: task-model-selection
description: Choose a model and reasoning effort for a Codex request under a cost, token, latency, or quality constraint. Use when asked to route requests, lower model spend, or decide when to escalate a task.
---

# Select a model by task

1. Identify the expected result, tools and context the request needs, and which mistakes would be expensive to fix. Check the live model picker or provider catalog before naming a model. Use only choices the current product and account expose.
2. Use a small model with low effort for bounded work with a clear acceptance check, such as extracting fields, classifying examples, and making a narrow edit with nearby tests. Use a general model with moderate effort for changes that cross files, tool workflows, or several constraints. Use a stronger or specialized model when the request needs capabilities the smaller one lacks, the context cannot be reduced safely, or a wrong answer carries a material cost. Match vision, computer use, long context, and tool access before comparing token prices.
3. Give each run the relevant inputs, a concrete completion check, and an output appropriate to its consumer. Use command-line filters, deterministic transformations, or small verification samples when these produce the result reliably. For long work, carry forward facts and open questions in a short checkpoint rather than reloading the entire history.
4. Escalate when verification fails, evidence conflicts, a required tool is missing, or retries are likely to cost more than one stronger run. Carry forward the original intent, relevant evidence, attempts, and failure. Correct a wrong command or missing dependency directly when a model upgrade cannot help.
5. For a repeated workflow, compare shortlisted models on the same representative inputs. Track tasks that pass on the first attempt, total input and output tokens including retries, time to a usable result, and human corrections. Keep the cheapest setting that reliably meets the user's acceptance criteria.

When the session cannot select models, explain that limitation briefly and apply the context and verification choices with the active model. If tools or user instructions limit delegation, use the recommendation for the current workflow without spawning agents or changing account settings.

Current availability and pricing can be checked in the [OpenAI model selection guide](https://developers.openai.com/api/docs/guides/model-selection) and [API pricing](https://openai.com/api/pricing/).
