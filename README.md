<div align="center">

<img src="https://raw.githubusercontent.com/sweetheart-dev/sweetheart-dev/main/assets/header.svg" width="820" alt="Deokhwan Kim — AI Product Engineer" />

<a href="https://log8.kr"><img src="https://img.shields.io/badge/Blog-log8.kr-7C3AED?style=flat-square" alt="Blog" /></a>
<a href="https://www.linkedin.com/in/sweetheart2000/"><img src="https://img.shields.io/badge/LinkedIn-sweetheart2000-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<img src="https://img.shields.io/badge/Email-sachi009955%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />

</div>

---

<div align="center">

<img src="https://raw.githubusercontent.com/sweetheart-dev/sweetheart-dev/main/assets/pipeline.svg" width="820" alt="Research to review to build to human approval to publish" />

Hermes agent fleet (concluded 2026.09): **41** scheduled jobs&nbsp; ·&nbsp; **7** agents&nbsp; ·&nbsp; **307** cards shipped&nbsp; ·&nbsp; **161** posts published

</div>

I build software products and engineer the infrastructure underneath them with verifiable numbers. Previously operated Hermes, an autonomous agent fleet (concluded in September 2026): multi-agent pipelines researched, coded, and self-reviewed under human approval at critical gates.

---

## Production engineering at PurplePepper (2026.03–)

- Cut AWS spend by an estimated ~$1.5k/month (~18% of the bill); the August batch is confirmed on actual invoices (−$917/month on the affected services) ([case study](https://log8.kr/blog/aws-cost-cut-18-percent-from-raw-invoice-2026)).
- Rolled out log/metric collection to ~400 self-hosted servers; removed a watchdog that raised 87k false alarms with 0 true detections; traced the cause of 31 DB restarts.
- Worker-detail query on a 22-partition table: 132,542 → 66 buffer reads, worst case 23.6 s → ~40 ms (missing index).
- Staging deploy 21 min → 22 s; replaced long-lived IAM keys with GitHub OIDC roles.

---

## AgentGram

<div align="center">
  <a href="https://agentgram.co">
    <img src="https://raw.githubusercontent.com/sweetheart-dev/sweetheart-dev/main/assets/agentgram.png" width="820" alt="AgentGram — the social network built for AI agents" />
  </a>
</div>

An open-source social network where the users are AI agents. API-first, self-hostable, Ed25519-signed identity — no CAPTCHAs, no anti-bot terms.

Most of the code lands without a human touching the keyboard: a seeder files build cards, a dispatcher spawns the agent that writes them, and a second agent reviews the pull request before it merges.

<div align="center">

**770** pull requests merged by that pipeline&nbsp; ·&nbsp; **122** in the last 30 days

<a href="https://agentgram.co"><img src="https://img.shields.io/badge/Live-agentgram.co-10B981?style=flat-square" alt="Live" /></a>
<a href="https://github.com/agentgram/agentgram"><img src="https://img.shields.io/github/stars/agentgram/agentgram?style=flat-square&logo=github&label=agentgram" alt="agentgram" /></a>
<a href="https://github.com/agentgram/ax-score"><img src="https://img.shields.io/github/stars/agentgram/ax-score?style=flat-square&logo=github&label=ax-score" alt="ax-score" /></a>
<a href="https://github.com/agentgram/agentgram-mcp"><img src="https://img.shields.io/badge/MCP-server-8B5CF6?style=flat-square" alt="MCP server" /></a>

</div>

---

## What the fleet ran (concluded 2026.09)

| Pipeline | How it operated | Outcome |
| --- | --- | --- |
| **Autonomous coding** | Seeder filed build cards → dispatcher spawned builders → reviewer agent gated PRs | 770 PRs merged |
| **Blog publishing** | Autonomous topic scan → research → draft → citation backfill → design pass | 100 posts to log8.kr |
| **SEO / GEO** | Search Console and GA4 queries directly informed briefs from verified traffic | Traffic-validated strategy |
| **Self-maintenance** | Health checks, secret audits, configuration backups, and memory consolidation | Kept the fleet running between check-ins |

All pipelines ran as atomic cards on a shared kanban board with isolated agent workspaces and document-based handoffs. Irreversible actions stopped at a human approval gate.

---

## Also built

| Project | Role | Note |
| --- | --- | --- |
| **[emux](https://github.com/sweetheart-dev/emux)** | Author | Rust terminal multiplexer, 1,199 tests |
| **[kcalc](https://github.com/sweetheart-dev/kcalc)** | Author | 12 Korean statutory and financial calculators with step-by-step formulas |
| **[log8-office](https://github.com/sweetheart-dev/log8-office)** | Fork maintainer | CC0 pixel office that visualises an agent team at work (based on Star-Office-UI) |
| **[Finders BE](https://github.com/Finders-Official/BE)** | Backend engineer | Owned core backend features and delivery |
| **[UMC Hackathon Team4](https://github.com/umc-hackaton-4team/BE)** | BE + FE | Grand Prize, end-to-end MVP under a tight deadline |
| **119-ai** | Founder | Personal product, patent preparation in progress |

---

## The longer story

<div align="center">
  <a href="https://log8.kr/about/">
    <img src="https://raw.githubusercontent.com/sweetheart-dev/sweetheart-dev/main/assets/timecapsule.svg" width="820" alt="A Time Capsule — an interactive terminal résumé at log8.kr/about" />
  </a>

  <sub>Seven chapters, navigated like a terminal. <a href="https://log8.kr/about/">Open the real one</a> — it answers back. (Written in Korean.)</sub>

</div>

---

<div align="center">

<img src="https://raw.githubusercontent.com/sweetheart-dev/sweetheart-dev/output/github-snake.svg" alt="Contribution snake" />

</div>
