## Bora Teker

Computer Science graduate from the University at Buffalo with internship experience in software engineering, backend development, and data science.

I mainly work with Python and Java, building AI agents and backend systems. I'm particularly interested in making AI applications more reliable, accurate, and cost-efficient through automated evaluation, agent orchestration, and failure recovery.

## AI Engineering Projects

### [Evidence-Grounded Research Agent](https://github.com/BoraTeker1/evidence-grounded-research-agent)

An autonomous research agent that retrieves web evidence, generates structured answers, and verifies whether individual claims are supported by their citations. Implements persistent execution state, SQLite checkpointing, automatic failure recovery, and context optimization.

**Benchmark results:**

- Reduced synthesis input token usage by **25.88%** through context optimization.
- Improved task completion under injected failures from **45% to 90%** across 20 controlled trials.
- Achieved **100% automated answer-check accuracy (20/20)** on a research benchmark.
- Achieved **97.9% citation support (47/48)** according to an LLM-based evaluator.

`Python` `OpenAI API` `Tavily` `Pydantic` `SQLite` `pytest`

### [Agentic Design Patterns](https://github.com/BoraTeker1/agentic-design-patterns)

Implemented five core agentic architectures from scratch, focusing on how AI agents reason, execute tools, manage state, and recover from failures.

**01 — ReAct Agent**

Built an iterative reasoning and tool-execution loop that dynamically selects tools, processes observations, and generates answers within a bounded execution budget.

**02 — Planning Agent**

Built an agent that decomposes complex requests into dependency-aware tasks, tracks execution state, and dynamically adjusts its plan based on intermediate results.

**03 — Code-Fixing Agent**

Developed a self-correcting code generation agent using a generator-critic architecture. Executes generated Python code against automated tests and iteratively repairs unsuccessful solutions using test failure feedback.

**04 — Intelligent Router**

Implemented confidence-based request classification and routing across specialized handlers. Evaluated classification accuracy and execution latency across **30 test requests**.

**05 — Multi-Agent Orchestration**

Built a supervisor-led system that coordinates specialized research, analysis, and writing agents. Implements structured delegation, source verification, execution tracing, and bounded execution.

`Python` `OpenAI API` `Pydantic` `Tavily` `pytest`

## Software Engineering Projects

### [Lumos Spray Copilot](https://github.com/BoraTeker1/lumos-spray-copilot)

An AI-assisted agricultural decision-support platform designed to reduce unnecessary pesticide applications. Combines a **deterministic decision engine** with safety constraints, human approval workflows, and immutable audit trails.

Designed the system to keep safety-critical decisions explainable and reviewable rather than relying solely on LLM-generated recommendations.

`Python` `FastAPI` `SQLAlchemy` `Next.js` `pytest`

### [Network AI](https://github.com/BoraTeker1/network-ai)

A full-stack job discovery platform that ingests **2,600+ job postings**, extracts candidate skills from resumes, and ranks opportunities using an explainable matching algorithm.

Built a deterministic scoring engine, automated job ingestion pipelines, application tracking, and AI-assisted outreach workflows.

[Live Application](https://network-ai-five.vercel.app)

`Python` `FastAPI` `SQLAlchemy` `Pydantic` `Next.js` `TypeScript`

### [QueuePilot — Incident Management API](https://github.com/BoraTeker1/queuepilot-incident-api)

An event-driven incident management backend that handles validated state transitions, duplicate alert prevention, persistent audit trails, and asynchronous event publishing through Apache Kafka.

Built with a focus on **backend reliability, data consistency, and event-driven architecture**.

`Java` `Spring Boot` `PostgreSQL` `Kafka`

### [Job Description Analyzer](https://github.com/BoraTeker1/job-description-analyzer)

An LLM-powered application that evaluates resumes against job descriptions, identifies skill gaps, and generates actionable recommendations to improve candidate-job alignment.

`Python` `OpenAI API` `Gradio`

## Currently Building

### Repository-Level Code Repair Agent

An autonomous software engineering agent designed to investigate bugs in existing Python repositories, identify root causes, generate patches, and iteratively validate repairs through isolated test execution.

The project focuses on **repository-level reasoning, automated debugging, sandboxed execution, and regression prevention**.

## Tech Stack

- **Languages:** Python, Java, C, C++, TypeScript, JavaScript, SQL
- **AI Engineering:** LLM agents, tool calling, planning, multi-agent orchestration, RAG, automated evaluation, context optimization, failure recovery
- **Backend:** FastAPI, Spring Boot, SQLAlchemy, PostgreSQL, SQLite, Kafka
- **Frontend:** Next.js, React, Tailwind CSS
- **Developer Tools:** Git, Docker, GitHub Actions, pytest

## Contact

- **Email:** [tekerbora@gmail.com](mailto:tekerbora@gmail.com)
- **LinkedIn:** [linkedin.com/in/borateker](https://www.linkedin.com/in/borateker/)
