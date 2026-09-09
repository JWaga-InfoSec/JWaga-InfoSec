# Jakemar Waga

### AI Analyst — I integrate AI into workflows that already exist.

I build systems that call LLM and vision models through APIs, prepare and normalize the data going in, validate what comes back, and handle the cases where the model gets it wrong. That last part is most of the work.

Before this: nearly three years of operational data analysis at Amazon, where the job was finding where a process was failing and why. Before that, thirteen years in law enforcement — intelligence and SWAT — turning incomplete field information into briefings someone had to make a decision on. Different domain, same instinct: figure out what actually broke, not what looks broken.

---

### What I build

**[Contract Lifecycle AI Integration](https://github.com/jakemarwaga/contract-lifecycle-ai)** — LLM + n8n + PandaDoc, four connected workflows
An LLM drafts a scope of work from form input; an output parser converts the response into structured data the PandaDoc API can consume, behind a human approval gate. The model writes the scope and nothing else — legal clauses live in the template where it cannot reach them. A webhook listener and a nightly sweep converge on one shared sub-workflow, so a missed webhook still files the contract.

**[AI Classification and Routing](https://github.com/jakemarwaga/ai-classification-routing)** — intake triage
An LLM classifies unstructured requests by type and urgency, replacing manual triage and cutting handoff time to seconds. Routing logic acts on the model output, dispatching notifications and vendor assignments down different paths. Failed classifications alert an administrator rather than stalling silently — that came directly out of watching where the model was unreliable in testing.

**[Multimodal Data Pipeline](https://github.com/jakemarwaga/multimodal-data-pipeline)** — images and text into one schema
Ingests images and free-form text, routes each to the appropriate model, and normalizes both outputs into a single structured record written to a datastore. The vision model only transcribes; both branches converge on one extractor, so adding a third input type means adding one branch, not a second pipeline.

**[RAG Knowledge Base](https://github.com/jakemarwaga/rag-knowledge-base)** — n8n + Supabase pgvector + OpenAI
Watches a document folder, indexes it into a vector store, and answers questions with citations — refusing to answer what it does not have. Includes a nightly cleanup for deleted documents behind a guard that fails closed rather than risk wiping the index. The write-up covers the faults found while building, including two that reported success while doing nothing.

---

### How I work

A green checkmark is not proof that anything happened. Most of what I have learned building these came from runs that reported success and did nothing — a suppressed error that destroyed the evidence, a validator suggestion accepted without asking why, a test that failed for the wrong reason. Validation checks structure, not logic. Anything that deletes needs a guard that fails closed. The most useful test of a retrieval system is the one where it should refuse to answer.

---

### Toolkit

**AI integration** — LLM and vision model APIs (OpenAI, Anthropic), prompt engineering and iteration, model selection by use case, output validation and structured parsing, REST APIs, webhooks, JSON interfaces
**Data pipelines** — schema normalization across input types, data cleaning and structuring, exploratory analysis of operational data, data integrity validation
**Monitoring** — performance tracking of deployed workflows, failure detection and alerting, exception handling, root cause analysis (5 Whys)
**Programming** *(foundational, actively building)* — Python, JavaScript including n8n Code nodes, Regex, Claude Code and AI-assisted development
**Automation** — n8n, Supabase, self-hosted deployment

---

### Security work

Earlier hands-on labs from the Correlation One Amazon CYBR program — Splunk, network telemetry, detection engineering:

- [SOC-Analyst-Detection-Lab](https://github.com/jakemarwaga/SOC-Analyst-Detection-Lab) — end-to-end SOC pipeline: Splunk SIEM, Sysmon, detection rules
- [SOC-Lab-Network-Detection-Telemetry-Analysis](https://github.com/jakemarwaga/SOC-Lab-Network-Detection-Telemetry-Analysis) — network detection and telemetry analysis

---

### Certifications

| | | |
|---|---|---|
| n8n102 — Integrations: APIs and Connected Workflows | n8n | Sept 2026 |
| Claude Academy: Claude Code 101 | Anthropic | Sept 2026 |
| Amazon CYBR 11 Honors Certificate | Correlation One | July 2026 |

**Education** — BS in Commerce, Financial Management Accounting · St. Mary's College, Philippines

---

### Connect

[LinkedIn](https://www.linkedin.com/in/jakemar-waga-17b7063ab)
