# Vinicius Fernandes

**Senior AI Engineer** in Rio Grande, Brazil (UTC-3). I build LLM agents, MCP servers and RAG systems on Python, FastAPI and PostgreSQL.

I have 7 years of backend and full-stack work behind me. Today I am co-founder and AI/Backend Engineer at Ambern, where we run WhatsApp agents for real customers. I am open to full-time remote roles.

Ambern: complete web apps, RAG and GraphRAG for technical documents, n8n automation and databases. [ambern.dev](https://ambern.dev) · [all projects](https://ambern.dev/projects/)

[Portfolio](https://vinicius-fernandes-ai.vercel.app) · [LinkedIn](https://www.linkedin.com/in/viniciusfmk36/) · vinicius@ambern.dev

## Start here

### [heavy-equipment-graphrag](https://github.com/devviniciusfmk-sys/heavy-equipment-graphrag) · [live demo](https://ambern.dev/graphrag/) · [1:42 film](https://ambern.dev/graphrag/#film)

Finds the right torque for a machine's serial number and shows the source that proves it. A knowledge graph keeps old and new manual versions apart, and the answer is refused when a check fails. The machine in the picture and its manuals are fictional.

`Python` `FastAPI` `PostgreSQL` `GraphRAG`

<a href="https://ambern.dev/graphrag/machine3d/"><img src="images/graphrag-machine-3d.png" alt="3D excavator with ten numbered parts. The swing motor seal is selected and the panel shows its torque, a safety warning and the manual excerpt" width="620"></a>

### [kyc-screening-demo](https://github.com/devviniciusfmk-sys/kyc-screening-demo) · [live demo](https://ambern.dev/screening/) · [1:14 film](https://github.com/devviniciusfmk-sys/kyc-screening-demo/blob/main/media/film.mp4)

Screens fictitious customer records against fictitious sanctions lists and shows the rule and the evidence behind each decision. In my tests it recognized 92 of 100 same-name pairs, with 3 false alarms in 100.

`Python` `FastAPI` `React` `TypeScript`

<a href="https://ambern.dev/screening/"><img src="images/kyc-screening.gif" alt="A fictional signup and a fictional sanctions list entry that differ by one letter, then the birth date and country that match" width="620"></a>

### [grokbot-crew-mcp](https://github.com/devviniciusfmk-sys/grokbot-crew-mcp)

An MCP task board that lets one orchestrator hand out work to other agents and collect the results. It starts read-only, and writes need an explicit mode.

`TypeScript` `MCP SDK v2` `SQLite`

<a href="https://github.com/devviniciusfmk-sys/grokbot-crew-mcp"><img src="images/grokbot-crew-mcp.png" alt="Terminal demo: the orchestrator sends a task and a simulated bot finishes it" width="620"></a>

### [rag-financial-pipeline](https://github.com/devviniciusfmk-sys/rag-financial-pipeline)

Questions and answers over public Brazilian company data. Vector search alone missed exact company names, so it mixes pgvector with trigram matching.

`Python` `FastAPI` `pgvector`

<a href="https://github.com/devviniciusfmk-sys/rag-financial-pipeline"><img src="images/rag-dashboard.jpg" alt="Dashboard over the 22,637 indexed records" width="620"></a>

### [NextUp](https://github.com/devviniciusfmk-sys/fullstack-tasks) · [live demo](https://nextup.ambern.dev)

A task manager that picks your next task and tells you why. It has an MCP server, so an agent can use it too.

`React` `Node` `PostgreSQL`

<a href="https://github.com/devviniciusfmk-sys/fullstack-tasks"><img src="images/nextup.png" alt="NextUp, Today view" width="620"></a>

### More work

- [Ambern CRM](https://github.com/devviniciusfmk-sys/llm-agent-crm) ([live demo](https://ambern.dev/crm/)): an AI agent suggests moving a deal and quotes the customer's message. A person approves it.
- [realtime-payments-pipeline](https://github.com/devviniciusfmk-sys/realtime-payments-pipeline): payment events through Kafka, Spark, dbt and Airflow, with replay checks. It runs locally on synthetic data.
- [openbot-scripts-mcp](https://github.com/devviniciusfmk-sys/openbot-scripts-mcp): a read-only-by-default MCP server to check on a team of agents.
- [multi-model-llm-router](https://github.com/devviniciusfmk-sys/multi-model-llm-router): one OpenAI-compatible endpoint that picks a model per task and falls back when a call fails.

## Results at work

- **Ambern** (since 2025): WhatsApp agents that handle 500+ conversations a month, and a checkout with 200+ orders a month.
- **NuvixTech** (2025 to 2026): LangGraph agents that cut lead qualification time by about 50%.
- **Vulkan** (2022 to 2024): Kafka pipelines with 1M+ messages a day, and API p95 latency down from about 900 ms to 200 ms.

## How I work

I use AI coding agents every day. I define the problem, the limits and the tests, and a different model reviews the code before I merge. I write down what a project does not do yet.

Portuguese (native) · Spanish (professional) · English (good reading and writing, speaking in progress)
