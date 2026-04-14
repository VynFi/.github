# VynFi

**Synthetic financial data for audit analytics, AML compliance, process mining, and ML training.**

VynFi generates statistically realistic financial datasets — journal entries, document flows, banking transactions, OCEL event logs — with Benford's Law compliance, cross-layer coherence, and ground-truth fraud labels. Powered by the [DataSynth](https://github.com/mivertowski/SyntheticData) Rust engine.

## Datasets on Hugging Face

| Dataset | Records | Description |
|---------|---------|-------------|
| [journal-entries-1m](https://huggingface.co/datasets/VynFi/vynfi-journal-entries-1m) | 2.1M line items | 40 columns, 6.9% fraud, 21% manual entries |
| [aml-100k](https://huggingface.co/datasets/VynFi/vynfi-aml-100k) | 748K transactions | 14 velocity features, 5% false-positive injection |
| [supply-chain-ocel](https://huggingface.co/datasets/VynFi/vynfi-supply-chain-ocel) | 20K events | Native OCEL 2.0 + 7.4K objects + 8K anomaly labels |
| [sar-narratives](https://huggingface.co/datasets/VynFi/vynfi-sar-narratives) | 156K transactions | AML labels + transaction evidence + SAR text |
| [audit-p2p](https://huggingface.co/datasets/VynFi/vynfi-audit-p2p) | 234 documents | P2P chains with three-way matching + fraud labels |
| [ocel-manufacturing](https://huggingface.co/datasets/VynFi/vynfi-ocel-manufacturing) | 344 events | Reconstructed process events for quick prototyping |

## Capabilities

- **14 AML typologies** with ground-truth labels, multi-party criminal networks, velocity features
- **Benford's Law compliant** — MAD < 0.006 across generated amount distributions
- **Cross-domain coherence** — IC net-zero, A = L + E per company, manufacturing GL proof (WIP → FG → COGS), payroll/treasury GL proofs
- **Big 4 audit methodologies** — KPMG Clara, PwC Aura, Deloitte Omnia, EY GAM (728–3,035 steps each)
- **OCEL 2.0 event logs** — 8 process types with variant analysis and conformance checking support
- **AI config generation** — describe your dataset in natural language or seed from a Swiss company profile (VynCo integration)
- **TB-scale output** — NDJSON streaming, Azure Blob with SAS downloads, BYO storage

## SDKs

```bash
pip install vynfi          # Python
cargo add vynfi            # Rust
dotnet add package VynFi   # .NET
```

```python
import vynfi

client = vynfi.VynFi(api_key="vf_live_...")
job = client.jobs.generate_config(config={
    "sector": "financial_services",
    "rows": 10000,
    "processModels": ["p2p", "o2c", "banking"],
})
completed = client.jobs.wait(job.id)
archive = client.jobs.download_archive(completed.id)
```

## Repositories

| Repository | Description |
|------------|-------------|
| [VynFiPortal](https://github.com/VynFi/VynFiPortal) | API (Rust/Axum) + Portal (Next.js) + Infrastructure (Terraform) |
| [VynFi-python](https://github.com/VynFi/VynFi-python) | Python SDK with 7 notebooks and 15+ examples |
| [VynFi-rust](https://github.com/VynFi/VynFi-rust) | Rust SDK |
| [VynFi-dotnet](https://github.com/VynFi/VynFi-dotnet) | .NET SDK |

## Links

| | |
|---|---|
| Website | [vynfi.com](https://vynfi.com) |
| Blog | [vynfi.com/blog](https://vynfi.com/blog) — 24 posts covering AML, audit analytics, process mining, streaming |
| Hugging Face | [huggingface.co/VynFi](https://huggingface.co/VynFi) |
| Pricing | [vynfi.com/pricing](https://vynfi.com/pricing) — free tier, no credit card |
| API | `https://api.vynfi.com/v1/` |
| Dashboard | [dashboard.vynfi.com](https://dashboard.vynfi.com) |

## Tech Stack

Rust engine (DataSynth, 16 crates) · Axum API · Next.js portal · Azure (AKS, PostgreSQL, Front Door) · Terraform · Flux CD · Claude Sonnet 4.5 (AI config generation via OpenRouter)
