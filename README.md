<h1 align="center">Namaste 👋, I'm Samba Siva Reddy</h1>
<h3 align="center">Database Engineer · PostgreSQL Internals · Distributed Systems · Systems Programming</h3>

<p align="center">
  <a href="https://sambasivareddy.in"><img src="https://img.shields.io/badge/Portfolio-sambasivareddy.in-0f172a?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="https://sambasivareddy.in/blog"><img src="https://img.shields.io/badge/Blog-Reading_PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="Blog"/></a>
  <a href="https://www.linkedin.com/in/samba-siva-reddy-ch"><img src="https://img.shields.io/badge/LinkedIn-samba--siva--reddy--ch-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://twitter.com/itzsamscc"><img src="https://img.shields.io/badge/X-@itzsamscc-000000?style=flat-square&logo=x&logoColor=white" alt="X"/></a>
  <a href="mailto:sambasivareddy.ch@zohomail.in"><img src="https://img.shields.io/badge/Email-Say_hello-EA4335?style=flat-square&logo=maildotru&logoColor=white" alt="Email"/></a>
  <a href="https://sambasivareddy.in/rss.xml"><img src="https://img.shields.io/badge/RSS-Subscribe-FFA500?style=flat-square&logo=rss&logoColor=white" alt="RSS"/></a>
</p>

I'm an AI Engineer (Database & PostgreSQL Internals) at **Teradata** in Hyderabad, India, working on **PostgreSQL internals** and **distributed database systems** — the query planner, executor and storage engine. Before that I spent over three years at **Zoho** on the core of a distributed PostgreSQL, where I built cross-shard statistics aggregation and cut p99 insert latency by 8x. I build PostgreSQL extensions in **C**, developer tools in **Go** and **Rust**, and write about what I find in the PostgreSQL source.

> *"The internals are where the interesting problems live."*

---

### ⚙️ Where I've worked

**Teradata** · *AI Engineer (Database & PostgreSQL Internals), Sep 2026 – present* · Hyderabad, India

**Zoho Corporation** · *Member Technical Staff, Jun 2023 – Sep 2026* (Project Trainee, Jan – May 2023) · Chennai, India

---

### 🌍 Open source

**PostgreSQL core · ANALYZE sampling hook** — a patch adding an extension hook into `ANALYZE`'s sample-row acquisition path, so plugins can supply custom sampling strategies for statistics collection. Under community review, target PostgreSQL 20. [CommitFest patch 6939 →](https://commitfest.postgresql.org/patch/6939/)

---

### 🐘 PostgreSQL tools I've built

| Project | What it does | Stack |
|---|---|---|
| [**pg_ext_memcheck**](https://github.com/samsiva-dev/pg_ext_memcheck) | Extension that diagnoses memory bugs in *other* extensions — MemoryContext leaks, wrong-context allocations and shmem overruns, caught from inside the running backend. | C · PG Extension |
| [**pg_mcp_server**](https://github.com/samsiva-dev/pg_mcp_server) | Local, offline PostgreSQL internals assistant — semantic search over the PG source, exposed as MCP tools in Zed and VS Code. Zero API cost. | Python · pgvector · Ollama · MCP |
| [**pg-log-parser**](https://github.com/samsiva-dev/pg-log-parser) | Parses PostgreSQL server logs, normalizes query fingerprints, and ranks the slowest queries and most frequent errors. | Rust · CLI |
| [**pg_join_optimizer**](https://github.com/samsiva-dev/pg_join_optimizer) | Statistics-driven join-order optimizer CLI for PostgreSQL. | Go · CLI |
| [**PG Radar**](https://github.com/samsiva-dev/PG-Radar) · [live](https://pg-radar-beta.vercel.app/) | One dashboard for the PostgreSQL community: pgsql-hackers & pgsql-committers threads, recent commits, CommitFest patches and Planet PostgreSQL. | Next.js · React |
| [**db_backup_utility**](https://github.com/samsiva-dev/db_backup_utility) | CLI to back up and restore databases and automate backup jobs. | Go · Cobra |

**Also:** [**Backend Papers Lab**](https://github.com/samsiva-dev/backend-papers-lab) (seven classic distributed-systems papers, rebuilt as small Rust labs) · [Multi-Domain Support Triage Agent](https://github.com/samsiva-dev/hackerrank-orchestrate-may26) (HackerRank Orchestrate hackathon — Python, Claude API, RAG) · [Error Cemetery](https://github.com/samsiva-dev/error-cemetery) (bury fixed errors, dig them up when they return — Go, SQLite) · [all projects →](https://sambasivareddy.in/projects)

---

### ✍️ Latest writing

Deep dives into the PostgreSQL source, verified against a running cluster — plus the full 9-module [**PostgreSQL Internals series**](https://sambasivareddy.in/blog/series/postgresql-internals).

<!-- BLOG-POST-LIST:START -->
- [WAL - How PostgreSQL remembers everything it was about to do](https://sambasivareddy.in/blog/wal-how-postgresql-remembers-everything-it-was-about-to-do) <sub>· Oct 2026</sub>
- [The Anatomy of Query Structure](https://sambasivareddy.in/blog/the-anatomy-of-query-structue) <sub>· Aug 2026</sub>
- [Vacuum - PostgreSQL way of clearing it's Debt](https://sambasivareddy.in/blog/vacuum-postgresql-way-of-clearing-its-debt) <sub>· Aug 2026</sub>
- [PostgreSQL Table Statistics: When, Where, and How They're Calculated](https://sambasivareddy.in/blog/postgresql-table-statistics-when-where-and-how-theyre-calculated) <sub>· Jun 2026</sub>
- [TableAmRoutine - your way of integrating a custom storage engine into PostgreSQL](https://sambasivareddy.in/blog/tableamroutine-your-way-of-integrating-a-custom-storage-engine-into-postgresql) <sub>· Jun 2026</sub>
<!-- BLOG-POST-LIST:END -->

[All posts →](https://sambasivareddy.in/blog)

---

### 🌱 Right now

- 🏢 At Teradata — PostgreSQL internals & distributed database systems
- 🦀 [**Backend Papers Lab**](https://github.com/samsiva-dev/backend-papers-lab): seven distributed-systems papers rebuilt as small Rust labs, Dec 2026 – Feb 2027. First up, *The Tail at Scale* — a fan-out simulator showing how a 1% slow-leaf rate becomes a 63% slow-root rate at fan-out 100, and how returning at 95% completeness cuts p95 latency from 210 ms to 5 ms. Next: Lamport Clocks and Raft.
- 📝 Writing PostgreSQL source-code walkthroughs and Backend Papers Lab notes as each lab lands

<sub>More on my [/now](https://sambasivareddy.in/now) page.</sub>

---

### 🔧 What I work with

**Backend & Infrastructure**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-008ECF?style=flat-square&logo=gin&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)

**Languages**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-191919?style=flat-square)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Cobra](https://img.shields.io/badge/Cobra_CLI-00ADD8?style=flat-square)
![CI/CD](https://img.shields.io/badge/CI%2FCD-555555?style=flat-square)

---

<p align="center">
  <sub>📬 Building something with PostgreSQL? <a href="https://sambasivareddy.in/contact">Let's talk.</a></sub>
</p>
