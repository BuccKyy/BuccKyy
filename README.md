<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="Tran Trung Duc — AI Engineer / Agent Systems" src="./assets/header-dark.svg" width="100%" />
</picture>

I design multi-agent backends and automation workflows where non-deterministic LLM outputs never trigger unverified external writes. Currently an AI Engineer / Agent Builder at **MaxflowAI** in Ho Chi Minh City, focused on durable state machines, API integrations, and evaluation harnesses.

[Portfolio](https://bucckyy.github.io) | [LinkedIn](https://www.linkedin.com/in/tranductrung-ai/) | [Apify Store](https://apify.com/buccky) | [RAG Repair Kit](https://trantrungduc3.gumroad.com/l/fpynri) | [Repositories](https://github.com/BuccKyy?tab=repositories) | [trantrungduc313@gmail.com](mailto:trantrungduc313@gmail.com)

---

### Selected systems

| Repository | Focus | Stack |
|---|---|---|
| [**HelioHub**](https://github.com/BuccKyy/HelioHub) | Local-first iPhone health lab for Amazfit Helio Strap: recovery, strain, sleep, live HR, and 3D workout replays (listed in [open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps)) | SwiftUI, SceneKit, WidgetKit |
| [**apify-rag-docs-chunker**](https://github.com/BuccKyy/apify-rag-docs-chunker) | Apify Store Actor crawling static docs into clean heading-aware JSON chunks with version hints and SHA-256 dedup for RAG & MCP | Python, Apify |
| [**apify-llm-token-compressor**](https://github.com/BuccKyy/apify-llm-token-compressor) | Apify Store Actor converting static HTML to compressed LLM-ready Markdown with exact per-page token savings stats | Python, Apify |
| [**agent-reliability-kit**](https://github.com/BuccKyy/agent-reliability-kit) | Guardrail patterns for LLM agents: tool allow-listing, schema validation, retry-with-feedback, and labelled fallbacks with offline tests | Python |
| [**payment-approval-agent-n8n**](https://github.com/BuccKyy/payment-approval-agent-n8n) | Event-driven approval workflow pairing LLM extraction and classification with finance checks, human gates, and Sheets audit history | n8n |
| [**ai-news-agent-n8n**](https://github.com/BuccKyy/ai-news-agent-n8n) | Scheduled ingestion pipeline polling 27 RSS feeds, scoring relevance with an LLM, and dispatching filtered digests to Telegram | n8n |
| [**prompt-master-for-codex**](https://github.com/BuccKyy/prompt-master-for-codex) | Codex workflow plugin converting rough engineering requests into scoped, testable execution specs | Python |
| [**Deep-PPG-Research-Core**](https://github.com/BuccKyy/Deep-PPG-Research-Core) | Training and evaluation pipeline for cuffless blood pressure estimation from physiological PPG signals | Python, PyTorch |
| [**Cuffless-BP-IoT-System**](https://github.com/BuccKyy/Cuffless-BP-IoT-System) | Real-time edge inference prototype connecting STM32 + MAX30102 hardware over Bluetooth to a mobile client | C, Kotlin |

---

### Experience & engineering focus

- **MaxflowAI** (Feb 2026 – Present, AI Engineer / Agent Builder): Shipped multi-agent workflows across sales, education, inventory, email, and HR for 700+ enterprise accounts. Built 12-table PostgreSQL schemas, Cloud Run webhook endpoints, Cloud Scheduler jobs, and deterministic Python/OCR reconciliation engines that reduced batch turnaround from 2–3 hours to under 3 minutes while cutting API token usage by >60% through context pruning and prompt caching. Backed deployments with Playwright QA and 500+ pytest tests.
- **SNOW Vietnam** (Apr 2025 – Oct 2025, QA/QC Specialist): Isolated edge-case failures across AI image/video features and consumer apps under low light and occlusion; maintained reproducible Jira defect telemetry and CI/CD regression suites.
- **ITR VN** (Nov 2024 – Feb 2025, AI Engineer Intern): Built Python, TensorFlow, and Keras signal-processing pipelines for PPG2BP-Net (~40% latency reduction via NumPy vectorization) alongside an STM32 + MAX30102 embedded C Bluetooth prototype.

**Recognition & education:** VPBank Technology Hackathon (2025, Senior Track) | Biomedical Engineering Innovation Competition (2025, Team Lead) | University of Science, VNU-HCM (Electronics & Telecommunications, coursework completed 2021–2025).

---

### Core stack

| Area | Tools |
|---|---|
| Agents & automation | Claude API, OpenAI API, Gemini, MCP, n8n, Zapier, Make, finite state machines, idempotency tokens |
| Backend & cloud | Python (Asyncio, Pydantic), FastAPI, Uvicorn, PostgreSQL, SQLite, Redis, Docker, Google Cloud Run, Cloud Scheduler |
| Testing & tooling | Pytest, Playwright, Git, Linux CLI, HTML/CSS, JavaScript/TypeScript, Claude Code, Cursor, Codex |
