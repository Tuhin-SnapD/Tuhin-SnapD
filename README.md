<div align="center">
  <a href="https://tuhinc.netlify.app"><img src="assets/banner.svg" width="100%" alt="Tuhin Chakrabarty, payments and backend systems. A diagram linking four projects: CodeMind, Conductor, Groundline and ModelMesh."/></a>
  <br/><br/>
  <a href="https://tuhinc.netlify.app"><img src="https://img.shields.io/badge/Portfolio-0B1220?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=3B82F6" alt="Portfolio: tuhinc.netlify.app"/></a> <a href="https://www.linkedin.com/in/tuhin-chakrabarty-1074aa19b/"><img src="https://img.shields.io/badge/LinkedIn-0B1220?style=for-the-badge&amp;logo=linkedin&amp;logoColor=3B82F6" alt="LinkedIn: tuhin-chakrabarty"/></a> <a href="mailto:tuhin.snapd@gmail.com"><img src="https://img.shields.io/badge/Email-0B1220?style=for-the-badge&amp;logo=gmail&amp;logoColor=3B82F6" alt="Email: tuhin.snapd@gmail.com"/></a>
  <br/>&nbsp;
</div>

**Tuhin Chakrabarty** · Software Engineer · Bengaluru, India

Software Engineer II at PayU, working on payments and backend systems in Python. Before that, global-markets technology at Bank of America.

<img src="assets/terminal.svg" width="100%" alt="Terminal session: whoami prints Tuhin Chakrabarty, Software Engineer II at PayU, Bengaluru, India; cat stack.txt prints Python, Go, PostgreSQL, Kafka, Kubernetes and AWS; ls ~/projects lists codemind, a codebase Q&amp;A tool with commit-pinned citations, and Traceveil, an audit console for personal-data deletion."/>

### Selected work

<p>
  <a href="https://github.com/Tuhin-SnapD/codemind"><img src="assets/codemind.svg" width="49%" alt="CodeMind card: indexes a Git repository into symbols, routes, tests and CI history, then answers with commit-pinned citations. Running, with a live demo. Python, FastAPI, Tree-sitter, Qdrant."/></a>
  <a href="https://github.com/Tuhin-SnapD/conductor"><img src="assets/conductor.svg" width="49%" alt="Conductor card: multi-agent orchestration control plane with durable checkpoints, policy and LLM gateways, and human approvals. MVP built: control plane and console running, local runner only."/></a>
  <a href="https://github.com/Tuhin-SnapD/groundline"><img src="assets/groundline.svg" width="49%" alt="Groundline card: multi-tenant enterprise RAG platform. Milestone 3: API, auth, RBAC, audit and PostgreSQL row-level security built; retrieval pipeline next."/></a>
  <a href="https://github.com/Tuhin-SnapD/ModelMesh"><img src="assets/modelmesh.svg" width="49%" alt="ModelMesh card: AI inference control plane at milestone 1, with the OpenAI-compatible gateway, routing, budgets and dashboard built."/></a>
</p>

**[CodeMind](https://github.com/Tuhin-SnapD/codemind)**: indexes a Git repository into files, symbols, routes, tests and CI history, then answers questions with commit-pinned citations. Python, FastAPI, Tree-sitter, Qdrant. [Live demo](https://tuhin-snapd-codemind.hf.space/).

**[Conductor](https://github.com/Tuhin-SnapD/conductor)**: multi-agent orchestration control plane with durable checkpoints, a deny-by-default policy gateway, an LLM gateway, approval gates bound to a canonical payload hash, tiered memory and a trace store. MVP built: FastAPI control plane, SQLite WAL persistence and an operational console, with a local Python runner that executes one agent and two tools end to end. No distributed worker yet.

**[Groundline](https://github.com/Tuhin-SnapD/groundline)**: multi-tenant enterprise RAG platform. Milestone 3: the platform layer is built, with a FastAPI control plane, JWT and argon2 auth, RBAC, an audit log and PostgreSQL row-level security behind two Alembic migrations. The retrieval pipeline (ingestion, hybrid search, citations) is next, and the console currently runs on fixture data.

**[ModelMesh](https://github.com/Tuhin-SnapD/ModelMesh)**: AI inference control plane and multi-provider LLM gateway. At milestone 1: an OpenAI-compatible `/v1/chat/completions` with SSE streaming across OpenAI, Anthropic and Ollama adapters, cost, latency and priority routing, circuit breakers, Redis rate limits, USD budgets with an idempotent ledger, a Next.js dashboard, and CI covering lint, types, tests and migrations.

**On PyPI**: [understudy-cli](https://pypi.org/project/understudy-cli/) (record tool calls once, replay them deterministically for agent tests), [trawl-batch](https://pypi.org/project/trawl-batch/) (bounded parallel map with per-task timeouts and retries), [plimsoll-loadline](https://pypi.org/project/plimsoll-loadline/) (training-loop numerics: NaN and gradient checks) and [traceveil-audit](https://pypi.org/project/traceveil-audit/) (evidence-first privacy deletion auditing).

### Open source

**Open pull requests in projects I don't own**: moto, Metaflow, cloud-custodian, rq, mimesis, redis-py, dask, celery, mypy, pylint, black, optics-framework, and the Razorpay and PhonePe payment SDKs. [See them all](https://github.com/pulls?q=is%3Apr+author%3ATuhin-SnapD).

### Activity

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Tuhin-SnapD&bg_color=0B1220&color=3B82F6&line=3B82F6&point=FFFFFF&area=true&hide_border=true&custom_title=Contribution%20activity" width="100%" alt="Daily contribution activity for Tuhin-SnapD over the last year."/>
</div>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Tuhin-SnapD&theme=github_dark&bg_color=0B1220&title_color=3B82F6&text_color=94A3B8&icon_color=3B82F6&border_color=1E293B" width="49%" alt="Most-used languages by commit volume: Python, then JavaScript, Go and TypeScript."/>
</p>

<div align="center">
  <img src="https://raw.githubusercontent.com/Tuhin-SnapD/Tuhin-SnapD/output/github-contribution-grid-snake-dark.svg" width="100%" alt="An animated snake moving through the contribution squares."/>
</div>

### Experience

<div><strong>Software Engineer II</strong>, PayU</div>
<div align="right"><sub>Dec 2025 to now &middot; Bengaluru, India</sub></div>

Building and maintaining backend systems in the payments domain, with Python, APIs and service-oriented engineering patterns.

<div><strong>Software Engineer</strong>, Bank of America</div>
<div align="right"><sub>Jul 2023 to Nov 2025 &middot; GIFT City, India</sub></div>

Worked on trade-booking and maintenance workflows for the Apex / Martini Global Repo Trading Platform. Built a Tornado API supporting the internal Optimus Global Markets chatbot, and a React-based QA automation tool that reduced manual testing time by about 90%.

### Tools

`Python` `Go` `PostgreSQL` `Kafka` `Kubernetes` `AWS`
