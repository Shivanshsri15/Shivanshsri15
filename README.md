<!--
  Paste into: github.com/Shivanshsri15/Shivanshsri15 → README.md
-->

<pre align="center">
╔══════════════════════════════════════════════════════════════════╗
║  shivansh@prod  ·  session opened  ·  uptime 13 months  ·  ● LIVE ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║   ███████╗██╗  ██╗██╗██╗   ██╗ █████╗ ███╗   ██╗███████╗██╗  ██╗ ║
║   ██╔════╝██║  ██║██║██║   ██║██╔══██╗████╗  ██║██╔════╝██║  ██║ ║
║   ███████╗███████║██║██║   ██║███████║██╔██╗ ██║███████╗███████║ ║
║   ╚════██║██╔══██║██║╚██╗ ██╔╝██╔══██║██║╚██╗██║╚════██║██╔══██║ ║
║   ███████║██║  ██║██║ ╚████╔╝ ██║  ██║██║ ╚████║███████║██║  ██║ ║
║   ╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝  ╚═╝  ╚═╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝ ║
║                                                                  ║
║         Backend engineer who puts AI agents into production      ║
║                    open to SWE-1 / SDE-1 roles                   ║
╚══════════════════════════════════════════════════════════════════╝
</pre>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=17&duration=2600&pause=700&color=00FF9C&center=true&vCenter=true&width=720&height=50&lines=risk+review%3A+5%E2%80%936+days+%E2%86%92+~30%E2%80%9340+seconds;status+engine%3A+1+truth+%C3%97+5+servers+%C2%B7+0+errors;ingest+mismatch%3A+~30%E2%80%9340%25+%E2%86%92+~0%25+%C2%B7+A%2B+VAPT" alt="key metrics typing" />
</p>

<p align="center">
  <code><a href="https://www.shivanshv0.space/">ssh portfolio</a></code>
  &nbsp;·&nbsp;
  <code><a href="https://linkedin.com/in/Shivanshsri15">ping linkedin</a></code>
  &nbsp;·&nbsp;
  <code><a href="mailto:Srivastavashivansh295@gmail.com">sudo hire</a></code>
  &nbsp;·&nbsp;
  <code><a href="https://github.com/Shivanshsri15">host github</a></code>
</p>

```diff
@@ boot shivansh.service @@
+ [ OK ] agents      5–6 days  →  ~30–40s   (10k+ POs)
+ [ OK ] status-core 1 source of truth across 5 servers
+ [ OK ] ingest      mismatch  ~30–40%  →  ~0%
+ [ OK ] security    A+ grade · VAPT certified
+ [ OK ] on-call     40+ incidents · mentored 2 interns
# ready — accepting SWE-1 / SDE-1 offers
```

<details>
<summary><code>▶ ./whoami --quick</code> &nbsp;click for the 10-second brief</summary>

<br/>

**Role:** Backend engineer @ Venwiz (VC-funded B2B SaaS) · 13 months in production  
**Owns:** status engines · ingest · security · multi-agent analytics · on-call  
**Degree:** B.Tech CS (Data Science), AKTU / ABES · expected 2027  
**Looking for:** SWE-1 / SDE-1 — backend, platform, or agent-tooling

</details>

---

### About

ex-swe with **13 months** of production experience at **Venwiz** (VC-funded B2B SaaS). I own core systems end-to-end — status engines, ingest pipelines, security, and multi-agent analytics — and stay for on-call.

B.Tech CS (Data Science), AKTU / ABES · expected **2027**

---

### Impact

```text
┌─────────────────────────┬──────────────┬──────────────────┐
│ What                    │ Before       │ After            │
├─────────────────────────┼──────────────┼──────────────────┤
│ PO risk analysis        │ 5–6 days     │ ~30–40 seconds   │
│ Ingest data mismatches  │ ~30–40%      │ ~0%              │
│ Status source of truth  │ scattered    │ 1 module / 5 srv │
│ Security grade          │ findings     │ A+ · VAPT        │
│ Manual reporting        │ 10+ days     │ 10+ auto jobs    │
└─────────────────────────┴──────────────┴──────────────────┘
```

Also: **40+** production incidents resolved · mentored **2** interns

---

### What I built at Venwiz

- **HawkAI** — 2-agent pipeline (Python, Google ADK) over **10,000+ POs**: Mongo signals → permission-scoped S3 bundles → root-cause + criticality ranking. Cut risk review from days to seconds (L&T, ControlS).
- **statusData v2** — one deterministic, IST-pinned status engine shared by **5 servers**. 0 errors since cutover.
- **L&T ingest** — NestJS + MongoDB Excel → auto-mapped, auto-locked POs. Mismatches ~30–40% → ~0% for 5–6 months.
- **Security** — led Astra remediation (personally fixed 15–20 / 30–40 findings), platform RBAC, XSS-safe comments → **A+ / VAPT**.
- **Pipelines** — 10+ cron + event jobs (Sheets sync, analytics, delay alerts).
- **Mobile** — offline-first React Native (Expo) sync engine; owned EAS releases.

---

### Architecture

```text
                   NestJS     Express    BullMQ       JWT
                      │          │          │          │
               ╔══════╧══════════╧══════════╧══════════╧══════╗
               ║                                              ║
   LangGraph ──╢  ┌────────────────┐        ┌────────────────┐╟── TypeScript
               ║  │   AGENT CORE   │════════│    API CORE    │║
  Google ADK ──╢  │ LLM pipelines  │        │ events + RBAC  │╟── Python
               ║  └────────────────┘        └────────────────┘║
         RAG ──╢               S H I V A N S H                ╟── Node.js
               ║         · 13 months in production ·          ║
   Vector DB ──╢  ┌────────────────┐        ┌────────────────┐╟── React
               ║  │   DATA CORE    │════════│   CLOUD CORE   │║
               ║  │ ingest + sync  │        │      AWS       │╟── React Native
               ║  └────────────────┘        └────────────────┘║
               ╚══════╤══════════╤══════════╤══════════╤══════╝
                      │          │          │          │
                   MongoDB     Redis     Docker    Terraform
```

---

### Projects

| Project | What it is | Links |
| --- | --- | --- |
| **PReCision** | AI code reviewer with whole-repo context (LangGraph + RAG + AST chunking) | [demo](https://precision-fe.onrender.com) · [repo](https://github.com/Shivanshsri15/PReCision) |
| **GPU Inference Gateway** | Spot GPUs that wake on request, sleep when idle *(in progress)* | [repo](https://github.com/Shivanshsri15/serverless-gpu-inference-gateway) |
| **Video Processing** | Async S3 → FFmpeg pipeline on ECS Fargate + Terraform | [repo](https://github.com/Shivanshsri15/VideoProcessing) |

---

### Stack

**Languages:** TypeScript · JavaScript · Python  
**Backend:** Node.js · NestJS · Express · BullMQ · JWT · RBAC  
**Data:** MongoDB · Redis · Atlas Vector Search  
**Agents:** Google ADK · LangGraph · RAG · LLM APIs  
**Cloud:** AWS (S3, EC2, ECS Fargate, IAM, VPC, ALB, ECR) · Terraform · Docker  
**Frontend:** React · React Native · Expo

---

### Hackathons & certs

```text
Hackoverse'24 ........ top 5   (led team of 4)
Webathon'24 .......... top 8   (led team of 4)
Code for Bharat ...... qualified
COMSOC HackX ......... qualified
AWS Academy .......... Cloud Foundations
```

---

### Contact

Open to **SWE-1 / SDE-1** — backend, platform, or agent-tooling roles.

**→ [Srivastavashivansh295@gmail.com](mailto:Srivastavashivansh295@gmail.com)** · [linkedin.com/in/Shivanshsri15](https://linkedin.com/in/Shivanshsri15) · [shivanshv0.space](https://www.shivanshv0.space/)

```console
shivansh@prod:~$ █
```
