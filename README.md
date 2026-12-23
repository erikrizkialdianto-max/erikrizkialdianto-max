Erik Rizki Aldianto

Full-Stack Web & AI Integration Engineer · DevOps & Quality Assurance
Malang, Indonesia · LinkedIn · GitHub
8+ years in production web infrastructure, database optimization, and software engineering.
I design, build, test, and operate end-to-end web and AI systems—bridging application code with rigorous QA guardrails and resilient server operations.

Engineering Lifecycle & Ownership

Tampilkan Kode
Download diagram SVG

Production Systems & Architecture


01. wa-pulse-ai — Real-Time WhatsApp Gateway & AI Group Summarizer

High-throughput messaging pipeline and analytics dashboard engineered to ingest thousands of group messages without UI latency.
• Architecture: Event-driven ingestion via Baileys → relational storage & composite indexing in PostgreSQL (Prisma) → background incremental digest generation via Google Gemini → media offloading to Cloudflare R2.
• Performance: Sub-50ms dashboard aggregation using SQL-level grouping and micro-cached Next.js (TypeScript) endpoints.

02. onprem-ai — Air-Gapped Hybrid RAG Document Assistant

Enterprise document intelligence system engineered for strict data privacy, running 100% on-premise without GPU or external cloud dependencies.
• Architecture: Python (FastAPI) backend combining lexical + vector retrieval (PostgreSQL), enforced by role-based Access Control Lists (ACL) and immutable audit trails.
• Reliability: Deterministic maker-checker validation and fail-closed security guardrails.

03. bd-workspace-modern & cakra-hris — Enterprise Operations & HRIS

• BD Workspace: Full-stack operational command center for sales workflow automation and SOP tracking (Live Deployment).
• Cakra HRIS: Modular Laravel & MySQL HR platform covering RBAC, attendance tracking, payroll tax compliance, and automated PHPUnit test suites.

Technical Matrix


Domain	Core Technologies & Practices
Full-Stack Engineering
	Next.js React TypeScript Node.js PHP Laravel Python FastAPI REST API
AI & Data Systems
	Hybrid RAG Google Gemini Baileys WA API PostgreSQL MySQL Prisma Qdrant
DevOps & Infrastructure
	Linux Administration Docker GitHub Actions CI/CD Cloudflare R2 Plesk / WHM LiteSpeed
Quality Assurance
	Automated Unit & E2E Testing UAT AI Guardrails Security Hardening Root-Cause Analysis

Technical MatrixEkspor ke Spreadsheet
