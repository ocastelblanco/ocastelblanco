# Oliver Castelblanco Martínez

**AI Orchestrator & Principal Solutions Architect | Agentic AI Systems & FinOps**

Bogotá, Colombia · [ocastelblanco.com](https://ocastelblanco.com) · [LinkedIn](https://www.linkedin.com/in/ocastelblanco/)

---
🇪🇸 [Leer en español](README.es.md)

## About

Software Solutions Architect and AI Integration Specialist with 20+ years of experience across EdTech, government, and cultural-sector platforms. I design and ship production systems end-to-end — requirements through deployment — using AI-agent orchestration as the primary delivery method, with every task instrumented and measured rather than estimated.

Focused on serverless architecture, FinOps (infrastructure that runs for close to $0/month), and applied AI that is evaluated, not assumed: RAG with measured quality, human-in-the-loop automation, and local/sovereign LLM pipelines for environments where data privacy is non-negotiable.

## Stack

`Angular (v21–22)` `TypeScript` `Node.js` `PHP` `AWS Lambda` `DynamoDB` `S3` `CloudFront` `API Gateway` `Terraform` `Firebase (Firestore / Auth)` `Docker` `Gemini API` `RAG` `n8n` `Supabase` `Ollama / local LLMs`

## Latest work: applied AI in production

Both systems run at [Le Tiende](https://letiende.co), the cultural space (bookstore, theater, café) in Bogotá that I co-founded in 2023.

**[Melquíades](https://github.com/ocastelblanco/babel-letiende)** — AI assistant that recommends books from Le Tiende's real inventory. Ask in natural language and it suggests 3 to 5 titles with price and shelf location, or says "we have nothing like that" when nothing fits. Hybrid RAG with tool use over 2,541 indexed books (Gemini, AWS Lambda, DynamoDB, Angular 22). Evaluated rather than assumed: a 67-case suite × 3 repetitions, prompt v9 at 95.9% pass rate with 0 invented books and 0 successful prompt injections, plus a manual review of 46 real answers (43 good, 3 wrong, 0 invented). Operated safely, with an admin panel that includes a kill switch, a daily spend cap and a manual review queue.
**Status:** live in production and open to the public since December 2, 2026 ([try it](https://babel.letiende.co)). Built on top of Babel, below.

**[SGCD](https://github.com/ocastelblanco/letiende-sgcd)** — Digital Content Management System. A team member sends a photo to a Telegram bot; the system extracts its content with vision (Gemini), writes an Instagram caption in Colombian Spanish, validates it with deterministic rules (length, allowed hashtags, required facts) and proposes it with approve/edit/regenerate/object buttons in the team's group. 10 n8n workflows, Supabase as database and audit trail, self-hosted on a free Oracle Cloud VM at close to $0/month. Measured: 20 of 20 end-to-end production runs (median 18.2 s), and 23 of 25 reviewed pieces approved by the team (56.5% without edits).
**Status:** in daily use by the Le Tiende team, phase 4 of 7. Automatic publishing is not built yet.

## Featured projects

Each of these is a real production system with measured delivery metrics — not estimates.

**[Babel](https://github.com/ocastelblanco/babel-letiende)** — Bookstore inventory & point-of-sale system for Le Tiende (Bogotá). ISBN scanning with automatic metadata enrichment, 3-level physical location mapping, and sales for an inventory of 3,000+ physical books. Shipped in 19 calendar days: 43h11m of measured effort across 149 tracked tasks, 79.2% executed by AI agents under human architectural direction. Infrastructure cost under $1/month. [Live](https://babel.letiende.co).

**[Comandante](https://github.com/ocastelblanco/comandante-letiende)** — Real-time order management system for Le Tiende's bar/café. Four dynamic roles, Firestore-backed real-time sync, automatic tip/tax split calculation for card terminals. Shipped to production in 6 calendar days, running at $0/month on Firebase's free tier — authorization enforced server-side in Firestore Security Rules, not just in the client.

**[Ágora](https://github.com/ocastelblanco/agora-letiende)** — Theater ticketing platform for Le Tiende. End-to-end flow with no overselling: temporary seat holds, QR-coded digital tickets, door-entry validation by scan, card and PSE payments. Serverless on AWS Lambda/DynamoDB/SES, under $1/month in infrastructure cost. In production since August 2026 ([live](https://agora.letiende.co)).

**[ConectaTech](https://github.com/ocastelblanco/conectatech.co)** — B2B EdTech platform on Moodle 5.2 for Colombian schools. Terraform-managed AWS infrastructure (EC2, RDS, CloudFront) plus a companion Angular + PHP admin panel for curriculum trees, bulk content import, activation pins, and enrollment — the layer Moodle doesn't provide natively. Runs at roughly $34–89/month.

**[ocastelblanco.com](https://github.com/ocastelblanco/www.olivercastelblanco.com)** — This site. Zoneless Angular 22 SSR on AWS Lambda, CloudFront + S3, with a dual-speed content architecture: versioned typed JSON for long-form case studies, Google Sheets → API → S3 for the microblog. PR-based CI/CD with automatic preview deployments and OWASP-hardened production headers.

**[ia-orchestration-skills](https://github.com/ocastelblanco/ia-orchestration-skills)** — Open-source Agent Skills that package my AI-assisted development cycle: project documentation bootstrap, per-task effort tracking and a limited JIT backlog.

## Experience

Architected the local-LLM document extraction pipeline (Ollama / Gemma) for Colombia's Escuela Superior de Administración Pública (ESAP) — structured extraction and validation for the national teacher registry, running fully on-premises for data sovereignty. Previously led automation and content architecture for Planeta Innovación's *aulaPlaneta* platform (Spain, 2019–2025, remote), and spent several years as digital education coordinator and technical liaison at Grupo Planeta Colombia. Co-founder and Director of Development at Mediateca (2010–2023), an EdTech studio that built virtual campuses still in operation.

## Get in touch

[LinkedIn](https://www.linkedin.com/in/ocastelblanco/) · [ocastelblanco.com](https://ocastelblanco.com) · ocastelblanco@gmail.com
