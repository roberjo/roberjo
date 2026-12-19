# John B. Roberts | Cloud Solutions Architect · AI Automation

<div align="center">
  <img src="./images/Gemini_Generated_Image_ewxrfeewxrfeewxr.png" alt="John B. Roberts at work in a server room" width="100%" />

  [![Blog](https://img.shields.io/badge/Blog-roberjo.github.io-222222?style=for-the-badge&logo=githubpages&logoColor=white)](https://roberjo.github.io)
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/roberjo)
  [![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:johnbroberts@gmail.com)
</div>

---

## 🚀 About Me

I design and build **high-leverage software systems**: cloud architectures on AWS, automation that removes toil, and AI workflows that put LLMs to work inside real engineering processes. My background is enterprise cloud architecture, so the things I build are **secure, cost-aware, observable, and tested**, whether that's a serverless platform, a vulnerability-remediation pipeline, or tooling around a COBOL batch shop.

**What I work on:** AI-powered automation · event-driven AWS architecture · infrastructure as code · legacy modernization · DevOps and security

---

## 💼 Featured Projects

### 🧱 [mainframe-frontier](https://github.com/roberjo/mainframe-frontier)
**Modern engineering around mainframe COBOL**
> A realistic COBOL batch shop (JCL job streams, copybooks, EBCDIC packed-decimal files) that runs in a container without a mainframe, surrounded by the tooling production shops rarely have: job visibility, data interfacing, monitoring, and a modern development loop.

**Tech:** Rust · GnuCOBOL · JCL · Docker · GitHub Actions

---

### 🎫 [ticket-remediation](https://github.com/roberjo/ticket-remediation)
**From vulnerability finding to pull request, automatically**
> Two pipelines: one turns ServiceNow application-vulnerability findings into Jira issues; the other has an LLM read the target repo, write the fix, and open a GitHub PR, then notifies the team over Teams, Slack, and email. Pluggable LLM providers (Claude, Gemini).

**Tech:** Python · Anthropic Claude API · Google Gemini · Jira · ServiceNow · GitHub API

---

### 🧰 [tool-enabler](https://github.com/roberjo/tool-enabler)
**Teach AI coding agents to use your tools**
> One catalog of "how to use this tool" knowledge for CLIs (`gh`, `kubectl`, `aws`, ...) and HTTP-only systems (Jira, Confluence, Slack, Splunk, Jenkins, Harness), compiled into the context format each agent reads: Claude Code Skills, `AGENTS.md`, `GEMINI.md`, and `copilot-instructions.md`.

**Tech:** Python · Claude Code · GitHub Copilot · Gemini CLI · Codex CLI

---

### ☁️ [aws-testing](https://github.com/roberjo/aws-testing)
**A full event-driven AWS app, deployed and tested on a laptop**
> Proof of concept evaluating fakecloud as a local AWS stand-in: ~70 Terraform resources (Lambda, API Gateway, SNS/SQS with DLQs, DynamoDB Streams, S3, Kafka, CloudFront, Route 53) plus a Next.js front end, verified by 22 end-to-end tests, with 15 documented emulator findings.

**Tech:** Terraform · AWS Lambda (Node.js) · SNS/SQS · DynamoDB · Kafka · Next.js

---

### 🚗 [VINScout](https://github.com/roberjo/VINScout)
**Used-vehicle opportunity screening**
> Pulls real listings every 6 hours, normalizes them by VIN, and gates every vehicle on its history (accident, salvage, flood) before ranking it on price, mileage, and NHTSA recall data. Runs entirely on free tiers.

**Tech:** TypeScript · React · Cloudflare Workers · Hono · D1 · GitHub Actions

---

### 📻 [world-radio](https://github.com/roberjo/world-radio) · [Live demo](https://roberjo.github.io/world-radio/)
**Listen to the world's radio on a live map**
> 5,000+ geo-located stations on an interactive clustered map, with HLS playback, a regional "radio scanner" mode, and shareable station lists.

**Tech:** TypeScript · Vite · Leaflet · HLS.js

---

### ⚜️ [who-robbed-lafayette](https://github.com/roberjo/who-robbed-lafayette) · [Play it](https://roberjo.github.io/lafayette/)
**A sarcastic 16-bit browser RPG set in LaGrange, Georgia**
> Somebody robbed the Lafayette statue. Its companion, [lafayette-square-christmas](https://github.com/roberjo/lafayette-square-christmas), is a pixel-art town square that lives through its whole calendar ([see it](https://roberjo.github.io/lafayette-square/)).

**Tech:** TypeScript · Vite

---

### More projects

| Project | What it is | Tech |
|---|---|---|
| [AuraStream](https://github.com/roberjo/AuraStream) | Serverless sentiment analysis API (real-time and batch) with PII protection and caching | Python · AWS Lambda · Comprehend · DynamoDB · Terraform |
| [AdPilot](https://github.com/roberjo/AdPilot) | Conversational AdTech agent system | Next.js · Vercel AI SDK · Claude / OpenAI / Gemini · Supabase |
| [intellidoc-rag-system](https://github.com/roberjo/intellidoc-rag-system) | RAG document intelligence: query and summarize large document sets | FastAPI · ChromaDB · PostgreSQL · OpenAI / Anthropic · Docker |
| [role-fusion](https://github.com/roberjo/role-fusion) · [demo](https://role-fusion.lovable.app/) | Role-based access control UI with granular permissions and dynamic roles | React · TypeScript · Tailwind · Radix UI |
| [guardrail-radar](https://github.com/roberjo/guardrail-radar) | Zero-budget content-discovery pipeline for an AI-assisted-development newsletter | Python · GitHub Actions · GitHub Pages |
| [roomba-telemetry](https://github.com/roberjo/roomba-telemetry) | Local-network telemetry and control dashboard for WiFi Roombas | Python |

---

## 🛠️ Technology Stack

| | |
|---|---|
| **Cloud** | AWS (Lambda, API Gateway, DynamoDB, S3, ECS, EKS, CloudWatch, Organizations) · Cloudflare Workers |
| **AI & agents** | Claude · Claude Code · Gemini · OpenAI · GitHub Copilot |
| **DevOps** | Terraform · AWS CDK · Docker · Kubernetes · GitHub Actions · Harness · Jenkins |
| **Languages** | Python · TypeScript · JavaScript · Rust · COBOL · C# · Bash |
| **Frameworks** | React · Next.js · FastAPI |

---

## 📚 Writing

More on the blog at **[roberjo.github.io](https://roberjo.github.io)**.

- **[Serverless Architecture Patterns for Enterprise Applications](serverless-patterns.md)** - Scalable patterns for modern applications
- **[Cost Optimization Strategies for AWS Infrastructure](aws-cost-optimization.md)** - Practical FinOps implementation
- **[Implementing Zero Trust Security in AWS](aws-zero-trust.md)** - Security-first architecture design
- **[Production Ready Microfrontend Build with Codex](Microfrontends-Build.md)** - Building a React portal on microfrontends with OpenAI Codex

---

## 📫 Let's Connect

I help organizations get real leverage from cloud and AI. If that's what you're working on, let's talk.

<div align="center">
  <a href="mailto:johnbroberts@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://linkedin.com/in/roberjo">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://roberjo.github.io">
    <img src="https://img.shields.io/badge/Blog-roberjo.github.io-222222?style=for-the-badge&logo=githubpages&logoColor=white" alt="Blog" />
  </a>
</div>

---

<div align="center">
  <p><strong>"Building reliable, secure, and scalable systems that give the people using them an unfair advantage."</strong></p>
  <p><em>Available for consulting, full-time opportunities, and speaking engagements</em></p>
</div>
