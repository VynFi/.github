# VynFi

**Synthetic Financial Data. One API.**

VynFi is a Data-as-a-Service platform for synthetic financial data, powered by a high-performance Rust engine generating **100K+ rows per second**. From journal entries and trial balances to labeled fraud scenarios — no real customer data required.

## What We Build

- **11 ERP process families** across 4 subledgers, 42 countries, and 10+ industry sectors
- **Fingerprint-calibrated output** matching real-world statistical distributions
- **Labeled anomalies** aligned to ACFE fraud categories for ML training and audit analytics
- **Multiple export formats** — Parquet, JSON, CSV, Neo4j, PyTorch Geometric

## Who It's For

| Audience | Use Case |
|----------|----------|
| **Fintech developers** | Generate test datasets for CI/CD pipelines and ML model training |
| **Audit & compliance teams** | Build and validate analytics without exposing client data |
| **Researchers & educators** | Access realistic financial data for curriculum and publications |

## Tech Stack

| | |
|---|---|
| Engine | Rust (16 crates, open-source via [DataSynth](https://github.com/ey-asu-rnd/SyntheticData)) |
| API | Rust + Axum |
| Portal | Next.js + TypeScript + Tailwind CSS |
| Infrastructure | Azure (AKS, PostgreSQL, Redis, Service Bus, Front Door) |
| IaC | Terraform |
| Deployment | GitHub Actions + Flux CD (GitOps) |

## SDKs

| Language | Repository | Package |
|----------|------------|---------|
| Python | [VynFi-python](https://github.com/VynFi/VynFi-python) | `pip install vynfi` |
| Rust | [VynFi-rust](https://github.com/VynFi/VynFi-rust) | `cargo add vynfi` |
| .NET | [VynFi-dotnet](https://github.com/VynFi/VynFi-dotnet) | `dotnet add package VynFi` |

## Links

| | |
|---|---|
| Website | [vynfi.com](https://vynfi.com) |
| API | `https://api.vynfi.com/v1/` |
| Dashboard | [dashboard.vynfi.com](https://dashboard.vynfi.com) |
| Documentation | [docs.vynfi.com](https://docs.vynfi.com) |
