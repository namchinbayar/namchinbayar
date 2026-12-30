<a href="https://bayar.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
    <img alt="Namchinbayar Naran — Founder & Lead Engineer at bayar.dev" src="./assets/header-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://bayar.dev"><img alt="bayar.dev" src="https://img.shields.io/badge/bayar.dev-platform-7ee7ff?style=flat-square&labelColor=0d1117"></a>
  <a href="https://bayar.dev/docs"><img alt="Docs" src="https://img.shields.io/badge/docs-read-a78bfa?style=flat-square&labelColor=0d1117"></a>
  <a href="https://www.linkedin.com/in/bayardev"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-bayardev-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=0d1117"></a>
  <a href="https://x.com/bayardotdev"><img alt="X" src="https://img.shields.io/badge/X-@bayardotdev-e6edf3?style=flat-square&logo=x&logoColor=white&labelColor=0d1117"></a>
  <a href="mailto:hi@bayar.dev"><img alt="Email" src="https://img.shields.io/badge/hi@bayar.dev-email-3fb950?style=flat-square&logo=maildotru&logoColor=white&labelColor=0d1117"></a>
</p>

I'm **Bayar**, a founder and student developer building [**bayar.dev**](https://bayar.dev). My focus is AI infrastructure, agent memory, developer tooling, and thoughtful product design. The homepage runs a live streaming AI terminal, with published performance measurements and a development log.

### Current focus

- **bayar.dev** — live AI streaming, request validation, rate limiting and public benchmarks.
- **recall** — a searchable personal knowledge base for people and coding agents, with hybrid search, session memory, metrics and MCP integration.
- **Developer workflows** — reusable pull-request reviews with GitHub Actions.
- **Product experiments** — small, focused applications, including starfall-arcade.

The work is early, bootstrapped and actively evolving. [Projects](https://bayar.dev/projects) · [Development log](https://bayar.dev/log)

### What a request looks like on bayar.dev

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/flow-dark.svg">
  <img alt="Live request flow: client → per-IP rate limit → validation → Claude Haiku 5.5 through the Anthropic API → stream back. Planned, not shipped: provider failover, PII guard, semantic cache, private VPC and BYOK" src="./assets/flow-light.svg" width="100%">
</picture>

### Measured, not claimed

<!-- BENCH:START -->
<p>
  <a href="https://bayar.dev/benchmarks">
  <img alt="TTFT p50: 629 ms" src="https://img.shields.io/badge/TTFT%20p50-629%20ms-7ee7ff?style=flat-square&labelColor=0d1117">
  <img alt="output p50: 210 tok/s" src="https://img.shields.io/badge/output%20p50-210%20tok%2Fs-a78bfa?style=flat-square&labelColor=0d1117">
  <img alt="success: 100%" src="https://img.shields.io/badge/success-100%25-3fb950?style=flat-square&labelColor=0d1117">
  <img alt="samples: 116" src="https://img.shields.io/badge/samples-116-8b949e?style=flat-square&labelColor=0d1117">
  </a>
</p>

<sub>Claude Haiku 5.5 (low effort), short chat, last 7 days, probed every hour. Method and raw data at <a href="https://bayar.dev/benchmarks">bayar.dev/benchmarks</a>.</sub>
<!-- BENCH:END -->

### Latest from the log

<!-- LOG:START -->
- [My terminal did not know its own site](https://bayar.dev/log/my-terminal-did-not-know-its-own-site) · <sub>Dec 21, 2026</sub>
- [My projects page said ledger could only read](https://bayar.dev/log/my-projects-page-said-ledger-could-only-read) · <sub>Dec 13, 2026</sub>
- [Search for a site that has no database](https://bayar.dev/log/search-for-a-site-that-has-no-database) · <sub>Dec 11, 2026</sub>
- [All entries →](https://bayar.dev/log)
<!-- LOG:END -->

### Stack

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white">
  <img alt="Vercel AI SDK" src="https://img.shields.io/badge/Vercel_AI_SDK-000000?style=for-the-badge&logo=vercel&logoColor=white">
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white">
  <img alt="AWS CDK" src="https://img.shields.io/badge/AWS_CDK-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white">
  <img alt="Stripe" src="https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white">
  <img alt="Claude" src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="MongoDB Atlas" src="https://img.shields.io/badge/MongoDB_Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white">
  <img alt="Apache Kafka" src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white">
  <img alt="Tailscale" src="https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white">
  <img alt="CachyOS" src="https://img.shields.io/badge/CachyOS-1793D1?style=for-the-badge&logo=archlinux&logoColor=white">
  <img alt="niri" src="https://img.shields.io/badge/niri-6E56CF?style=for-the-badge&logo=wayland&logoColor=white">
</p>

### Selected work

| Project | What it is |
| --- | --- |
| [**recall**](https://github.com/namchinbayar/recall) | Personal knowledge base and agent memory: hybrid search, reranking, session notes, metrics and MCP. Public source. |
| [**kiro-workflows**](https://github.com/namchinbayar/kiro-workflows) | Reusable GitHub Actions workflow for automated, review-only pull request feedback. |
| [**starfall-arcade**](https://github.com/namchinbayar/starfall-arcade) | A small browser game written in HTML, CSS and JavaScript, deployed with AWS CDK. |
| [**More projects**](https://bayar.dev/projects) | Project notes, experiments and the wider portfolio. |

[bayar.dev organization](https://github.com/bayardotdev)


<sub>ORCID <a href="https://orcid.org/0009-0001-5896-7447">0009-0001-5896-7447</a> · commits signed with SSH via 1Password</sub>
