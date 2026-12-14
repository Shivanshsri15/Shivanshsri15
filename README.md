<!--
  SINGLE-FILE GitHub profile README
  Paste ALL of this into: github.com/Shivanshsri15/Shivanshsri15 → README.md
  No extra assets required.
-->

<pre align="center">
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║   ███████╗██╗  ██╗██╗██╗   ██╗ █████╗ ███╗   ██╗███████╗██╗  ██╗            ║
║   ██╔════╝██║  ██║██║██║   ██║██╔══██╗████╗  ██║██╔════╝██║  ██║            ║
║   ███████╗███████║██║██║   ██║███████║██╔██╗ ██║███████╗███████║            ║
║   ╚════██║██╔══██║██║╚██╗ ██╔╝██╔══██║██║╚██╗██║╚════██║██╔══██║            ║
║   ███████║██║  ██║██║ ╚████╔╝ ██║  ██║██║ ╚████║███████║██║  ██║            ║
║   ╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝  ╚═╝  ╚═╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝            ║
║                                                                              ║
║          shivansh@prod  ·  tty1  ·  uptime 13 months  ·  SEEKING SWE-1       ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
</pre>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=18&duration=2800&pause=800&color=00FF9C&center=true&vCenter=true&width=740&height=55&lines=Backend+engineer+%7C+AI+agents+in+production;risk+review+5%E2%80%936d+%E2%86%92+~30%E2%80%9340s+%7C+10k%2B+POs;status+engine+%C3%975+servers+%7C+A%2B+VAPT+%7C+40%2B+incidents" alt="typing" />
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

---

```console
shivansh@prod:~$ tmux attach -t prod
```

```text
┌─ tmux: shivansh@prod ─────────────────────────────────────────────────────────┐
│ [0] status-engine*   [1] agents   [2] ingest   [3] oncall                     │
├────────────────────────────────────┬──────────────────────────────────────────┤
│ pane0 · STATUS CLUSTER             │ pane1 · AGENT LATENCY (HawkAI)           │
│                                    │                                          │
│ HOST     ROLE      STATE   ERR     │ p50  ████████████░░░░░░░░  ~32s          │
│ srv-01   primary   UP      0       │ p95  ██████████████░░░░░░  ~40s          │
│ srv-02   replica   UP      0       │ base ████████████████████  5–6 DAYS      │
│ srv-03   replica   UP      0       │ POs  ████████████████████  10,000+       │
│ srv-04   worker    UP      0       │                                          │
│ srv-05   worker    UP      0       │ stack: Python · Google ADK · 2 agents    │
│                                    │ gain : 5–6 days → ~30–40 seconds         │
│ truth: 1 module · IST-pinned       │                                          │
│ shared by 5 servers · 0 errors     │                                          │
├────────────────────────────────────┴──────────────────────────────────────────┤
│ pane2 · INGEST RECONCILIATION                                                 │
│ mismatch_rate  ████████████████████  ~0%   (was ~30–40%)  ·  auto-lock ON     │
├───────────────────────────────────────────────────────────────────────────────┤
│ STATUS │ 13mo prod │ 40+ incidents │ A+/VAPT │ 10+ pipelines │ mentor×2 │ ●   │
└───────────────────────────────────────────────────────────────────────────────┘
```

---

```console
shivansh@prod:~$ ./help
```

<details open>
<summary><code>▶ ./help</code> — expand every surface below</summary>

<br/>

```text
┌──────────────┬────────────────────────────────────────────────────────────┐
│ COMMAND      │ WHAT YOU GET                                               │
├──────────────┼────────────────────────────────────────────────────────────┤
│ ./boot       │ service bring-up log                                       │
│ ./metrics    │ production SLI board                                       │
│ ./whoami     │ architecture chassis                                       │
│ ./trace      │ nested HawkAI agent run (click each node)                  │
│ ./topology   │ mermaid deploy graph                                       │
│ ./systems/*  │ status · ingest · security · mobile · pipelines            │
│ ./bin/*      │ precision · gpu-gateway · video · trophies                 │
│ ./oncall     │ incident drawers (from 40+)                                │
│ ./stack      │ runtime tree                                               │
│ ./rfc        │ hire proposal                                              │
│ man shivansh │ manual page                                                │
│ strings      │ core dump (easter egg)                                     │
└──────────────┴────────────────────────────────────────────────────────────┘
         tip: every line starting with ▶ is clickable
```

</details>

---

```console
shivansh@prod:~$ systemctl status shivansh.service
```

<details>
<summary><code>▶ ./boot</code> — bring-up sequence</summary>

<br/>

```diff
@@                      BOOTING  shivansh.service                      @@
+ [  OK  ]  agents         risk review: 5-6 days  ->  ~30-40 seconds
+ [  OK  ]  status-core    1 source of truth for 5 servers · 0 errors
+ [  OK  ]  ingest         data mismatch: ~30-40%  ->  ~0%
+ [  OK  ]  security       A+ grade, VAPT certified
+ [  OK  ]  pipelines      10+ cron and event-driven jobs
+ [  OK  ]  mobile-sync    offline-first RN · queues · retries
+ [  OK  ]  on-call        40+ incidents resolved
+ [  OK  ]  mentor         2 interns · PRs every sprint
! [ BUSY ]  gpu-gateway    compiling Spot LLM inference...
# system ready. accepting offers for SWE-1 / SDE-1 roles.
```

</details>

---

```console
shivansh@prod:~$ cat /var/log/sli/production.prom
```

```text
╔══════════════════════╤══════════════╤══════════════╤═════════════════════════╗
║ SLI                  │ BEFORE       │ AFTER        │ METHOD                  ║
╠══════════════════════╪══════════════╪══════════════╪═════════════════════════╣
║ po_risk_analysis     │ 5–6 days     │ ~30–40 sec   │ HawkAI · 10k+ POs       ║
║ ingest_mismatch_rate │ ~30–40% MoM  │ ~0%          │ L&T Excel→PO · 5–6 mo   ║
║ status_truth_sources │ N writers    │ 1 / 5 hosts  │ IST-pinned · 0 errors   ║
║ reporting_load       │ 10+ day/cyc  │ automated    │ 10+ cron + event jobs   ║
║ security_posture     │ findings open│ A+ · VAPT    │ Astra · RBAC · XSS-safe ║
║ oncall_closed        │ —            │ 40+          │ low → critical          ║
╚══════════════════════╧══════════════╧══════════════╧═════════════════════════╝
```

---

```console
shivansh@prod:~$ ./whoami --verbose
```

```text
                   NestJS     Express    BullMQ       JWT
                      │          │          │          │
               ╔══════╧══════════╧══════════╧══════════╧══════╗
               ║                                              ║
   LangGraph ──╢  ┌────────────────┐        ┌────────────────┐╟── TypeScript
               ║  │   AGENT CORE   │════════│    API CORE    │║
  Google ADK ──╢  │ LLM pipelines  │        │ events + RBAC  │╟── Python
               ║  └────────────────┘        └────────────────┘║
      CrewAI ──╢               S H I V A N S H                ╟── Node.js
               ║         · 13 months in production ·          ║
         RAG ──╢  ┌────────────────┐        ┌────────────────┐╟── React
               ║  │   DATA CORE    │════════│   CLOUD CORE   │║
   Vector DB ──╢  │ ingest + sync  │        │      AWS       │╟── React Native
               ║  └────────────────┘        └────────────────┘║
               ║                                              ║
               ╚══════╤══════════╤══════════╤══════════╤══════╝
                      │          │          │          │
                   MongoDB     Redis     Docker    Terraform
```

---

```console
shivansh@prod:~$ ./trace hawkai --expand
```

<details>
<summary><code>▶ RUN hawkai_req</code> &nbsp;· wall ~34s · was 5–6 days · agents=2 · POs=10,000+</summary>

<br/>

```text
┌─ AGENT TRACE ───────────────────────────────────────────────────────┐
│  Mongo signals → permission-scoped S3 → agent_01 → agent_02 → out   │
└─────────────────────────────────────────────────────────────────────┘
```

<details>
<summary><code>▶ [1/4] node:extract_signals</code> &nbsp;· MongoDB · OK</summary>

<br/>

```text
in  : PO hierarchy (workspace → project → PO → line → milestone)
op  : deterministic signal extraction (no LLM yet)
out : signal_bundle[] · IST-aligned
```

</details>

<details>
<summary><code>▶ [2/4] node:scope_to_s3</code> &nbsp;· AWS S3 · OK</summary>

<br/>

```text
op  : write permission-scoped analysis bundles
why : agents must never see out-of-policy rows
out : s3://…/bundles/{workspace}/{run_id}.json
```

</details>

<details>
<summary><code>▶ [3/4] node:agent_01_root_cause</code> &nbsp;· Python + Google ADK · OK</summary>

<br/>

```text
op  : link priority alerts → root-cause insights
who : enterprise clients (L&T, ControlS)
out : alert ↔ cause edges
```

</details>

<details>
<summary><code>▶ [4/4] node:agent_02_criticality</code> &nbsp;· Python + Google ADK · OK</summary>

<br/>

```text
op   : re-rank by criticality
was  : 5–6 days of manual risk review
now  : ~30–40 seconds end-to-end
exit : 0   # owned end-to-end
```

</details>

</details>

---

```console
shivansh@prod:~$ ./topology
```

```mermaid
flowchart LR
  subgraph IN["INGEST"]
    X[Excel / feeds] --> I[NestJS ingest]
    I --> M[(MongoDB)]
  end

  subgraph CORE["STATUS ENGINE v2"]
    M --> S[IST-pinned truth]
    S --> H1[srv-01]
    S --> H2[srv-02]
    S --> H3[srv-03]
    S --> H4[srv-04]
    S --> H5[srv-05]
  end

  subgraph ASYNC["QUEUES"]
    S --> R[(Redis)]
    R --> B[BullMQ 10+ jobs]
  end

  subgraph AGENTS["AGENT CORE"]
    B --> A1[ADK agent_01]
    A1 --> A2[ADK agent_02]
    A2 --> S3[(S3 bundles)]
  end

  subgraph EDGE["EDGE"]
    S --> API[NestJS + JWT/RBAC]
    API --> WEB[Dashboards]
    API --> MOB[RN offline sync]
  end
```

---

```console
shivansh@prod:~$ ls ./systems ./bin
```

<details>
<summary><code>▶ ./systems/status-engine</code> — one writer · five readers · zero drift</summary>

<br/>

```text
┌────────────┬────────────────────────────────────────────────┐
│ PROBLEM    │ status written ad-hoc across hierarchy levels  │
│ BLAST      │ near-daily incorrect client-visible state      │
│ FIX        │ single deterministic IST-pinned module         │
│ FAN-OUT    │ shared by 5 servers as source of truth         │
│ VERIFY     │ 0 errors recorded since cutover                │
└────────────┴────────────────────────────────────────────────┘
```

</details>

<details>
<summary><code>▶ ./systems/ingest</code> — Excel in · locked POs out</summary>

<br/>

```text
┌────────────┬────────────────────────────────────────────────┐
│ INPUT      │ complex Excel (enterprise onboarding)          │
│ PIPELINE   │ NestJS + Mongo · parse → map → create → lock   │
│ BEFORE     │ 1+ day manual setup / client                   │
│ AFTER      │ mismatch ~30–40% → ~0% for 5–6 months          │
└────────────┴────────────────────────────────────────────────┘
```

</details>

<details>
<summary><code>▶ ./systems/security</code> — A+ · VAPT · RBAC</summary>

<br/>

```text
Astra findings closed personally ..... 15–20 / 30–40
Platform RBAC ........................ core contributor
XSS-safe rich-text comments .......... realtime HTML sanitize
Outcome .............................. A+ grade + VAPT cert
```

</details>

<details>
<summary><code>▶ ./systems/mobile-sync</code> — offline-first React Native</summary>

<br/>

```text
Android-first Expo + fault-tolerant sync
queues · retries · conflict resolution
~50–60 updates / user / day (beta)
owned EAS builds + releases
```

</details>

<details>
<summary><code>▶ ./systems/pipelines</code> — 10+ cron + event jobs</summary>

<br/>

```text
Sheets sync · multi-dim analytics · delay alerts
replaced 10+ days of manual reporting / cycle
```

</details>

<details>
<summary><code>▶ ./bin/precision</code> — AI code review · whole-repo context · LIVE</summary>

<br/>

```text
┌─ PReCision ─────────────────────────────────────────────────┐
│ NestJS · LangGraph · Gemini · RAG · Atlas Vector · Docker   │
│ reviews against the REPO — not just the diff                │
│ AST-aware chunking · incremental GitHub webhook indexing    │
└─────────────────────────────────────────────────────────────┘
```

[**live demo**](https://precision-fe.onrender.com) · [**source**](https://github.com/Shivanshsri15/PReCision)

</details>

<details>
<summary><code>▶ ./bin/gpu-gateway</code> — Spot GPU LLM serving · WIP</summary>

<br/>

```diff
+ done : TypeScript API · Python worker · local queue
- todo : AWS Spot lifecycle · vLLM · Terraform · benches
# goal : GPU off → request → GPU on → idle → GPU off
```

[**source**](https://github.com/Shivanshsri15/serverless-gpu-inference-gateway)

</details>

<details>
<summary><code>▶ ./bin/video-pipeline</code> — async FFmpeg on ECS Fargate</summary>

<br/>

```text
BullMQ worker: S3 → FFmpeg (H.264 + thumbs) · retry/backoff
Terraform: multi-AZ VPC · ALB · split API/worker Fargate
least-privilege IAM · Secrets Manager
```

[**source**](https://github.com/Shivanshsri15/VideoProcessing)

</details>

<details>
<summary><code>▶ ./bin/trophies</code></summary>

<br/>

```text
Hackoverse'24 ........ top 5     (led team of 4)
Webathon'24 .......... top 8     (led team of 4)
Code for Bharat ...... qualified (national)
COMSOC HackX ......... qualified
AWS Academy .......... Cloud Foundations
# next: AWS Solutions Architect – Associate
```

</details>

---

```console
shivansh@prod:~$ journalctl -u oncall
```

<details>
<summary><code>▶ ./oncall</code> — curated from 40+ incidents</summary>

<br/>

<details>
<summary><code>[SEV-2] status drift under concurrent writes</code></summary>

<br/>

```text
┌─ TIMELINE ──────────────────────────────────────────────────┐
│ T+0     detect    client-visible incorrect status           │
│ T+12m   bisect    divergent writers across hierarchy        │
│ T+45m   mitigate  pin reads · freeze ad-hoc writers         │
│ T+fix    fix       single IST-pinned module · 5-server share │
│ T+∞     verify    0 status-engine errors post-cutover       │
├─────────────────────────────────────────────────────────────┤
│ LESSON  distributed convenience writes become daily pages   │
└─────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary><code>[SEV-2] ingest field mismatch · schema drift</code></summary>

<br/>

```text
DETECT   support + dashboard divergence
BLAST    bad rows into PO mapping path
FIX      tighten parse/map/lock · auto-lock after import
RESULT   mismatch ~30–40% → ~0% sustained 5–6 months
```

</details>

<details>
<summary><code>[SEV-1 path] Astra remediation → A+ / VAPT</code></summary>

<br/>

```text
closed personally  15–20 / 30–40 findings
also shipped       platform RBAC + XSS-safe comments
outcome            A+ security grade · VAPT certified
```

</details>

Also mentored **2 interns** — split features, reviewed PRs every sprint.

</details>

---

```console
shivansh@prod:~$ tree ./runtime
```

<details>
<summary><code>▶ ./stack</code></summary>

<br/>

```text
runtime/
├── serving/   NestJS · Express · REST · JWT · RBAC
├── data/      MongoDB · Mongoose · Redis · Atlas Vector Search
├── queues/    BullMQ · cron · event-driven pipelines
├── agents/    Google ADK · LangGraph · RAG · LLM APIs
├── cloud/     AWS (S3, EC2, ECS Fargate, IAM, VPC, ALB, ECR,
│              Secrets Manager) · Terraform · Docker
└── clients/   React · React Native · Expo

languages: TypeScript · JavaScript · Python
```

</details>

---

```console
shivansh@prod:~$ cat RFC/0001-hire-shivansh.md
```

<details>
<summary><code>▶ ./rfc</code> — hire proposal</summary>

<br/>

```text
┌─ RFC 0001 — HIRE SHIVANSH ──────────────────────────────────┐
│ Status  : OPEN                                              │
│ Seeking : SWE-1 / SDE-1                                     │
│ Degree  : B.Tech CS (Data Science), AKTU · expected 2027    │
│                                                             │
│ MUST    backend / platform / agent-tooling ownership        │
│ SHOULD  messy production systems + on-call culture          │
│ MAY     TypeScript + Python polyglot teams                  │
│                                                             │
│ portfolio  https://www.shivanshv0.space/                    │
│ linkedin   https://linkedin.com/in/Shivanshsri15            │
│ email      Srivastavashivansh295@gmail.com                  │
│ phone      +91 8178230966                                   │
└─────────────────────────────────────────────────────────────┘
```

<p align="center">
  <code><a href="mailto:Srivastavashivansh295@gmail.com?subject=RFC%200001%20%E2%80%94%20let%27s%20talk">mailto: propose merge →</a></code>
</p>

</details>

---

<details>
<summary><code>▶ man 1 shivansh</code></summary>

<pre>
SHIVANSH(1)                    User Commands                    SHIVANSH(1)

NAME
       shivansh — backend engineer; agents, status engines, pipelines

SYNOPSIS
       shivansh [--stack=nestjs|python] [--mode=build|oncall|mentor] TARGET

DESCRIPTION
       Designs the source of truth first. Puts LLMs on the edge of a
       deterministic core. Ships. Carries the pager.

OPTIONS
       --dry-run          design before code
       --mode=oncall      while (bug.isOpen) investigate
       --mode=mentor      split work; review every sprint

EXIT STATUS
       0   shipped and monitored
       1   blocked on dependency
       2   incident in progress

SEE ALSO
       precision(1), status-engine(8), hawkai(8), RFC 0001

BUGS
       Report via pull request with a reproducible trace.
</pre>

</details>

<details>
<summary><code>▶ strings ./core.dump</code> — can you read it?</summary>

<br/>

```text
00000000: 6f6e 6520 7772 6974 6572 2e20 6669 7665  one writer. five
00000010: 2072 6561 6465 7273 2e20 7a65 726f 2064   readers. zero d
00000020: 7269 6674 2e20 6275 696c 6420 7769 7468  rift. build with
00000030: 206d 652e                                 me.
```

<details>
<summary><code>▶ xxd -r</code> — decode</summary>

```text
one writer. five readers. zero drift. build with me.
```

**→ [open a connection](mailto:Srivastavashivansh295@gmail.com)**

</details>
</details>

```console
shivansh@prod:~$ █
```

<p align="center">
  <sub><code>single-file · phosphor terminal · click every ▶</code></sub>
</p>
