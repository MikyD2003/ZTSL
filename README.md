# Zero-Training Source License (`ZTSL-1.0`)

[![License: ZTSL-1.0](https://img.shields.io/badge/License-ZTSL--1.0-red?style=flat)](LICENSE)

**Permissive MIT-style source-available terms for everyone — with zero training or ingestion rights for AI companies.**

`ZTSL-1.0` grants MIT-style permissions to copy, modify, merge, publish, distribute, sublicense, and sell software, research, prose, benchmarks, and other work, while explicitly excluding **all AI companies, foundation model developers, and data brokers** from any rights whatsoever and reserving all text-and-data-mining rights (including under EU DSM Directive Art. 4(3)).

## Why This Exists

On December 18, 2026, major AI labs expanded safeguards blocking public users from conducting open LLM pretraining research (including pretraining data, tokenizers, model architectures, optimizers, and scaling across all model sizes) and capped the AI R&D capabilities of released models — while keeping their own internal research models uncapped.

Public builders should not have to donate code, research, benchmarks, or prose to labs that restrict public AI R&D while keeping their own internal models unrestricted.

## What `ZTSL-1.0` Covers

- **Excluded:** All commercial and non-commercial AI companies, foundation model providers, research laboratories, data brokers, and automated crawlers engaged in developing, pre-training, post-training, fine-tuning, distilling, hosting, or commercializing AI or machine learning models — across **code, research, prose, documentation, benchmarks, datasets, weights, prompts, and configurations**.
- **Prohibited Uses:** Any automated scraping, text-and-data mining, embedding generation, Retrieval-Augmented Generation (RAG) indexing, dataset aggregation, synthetic data generation, or model evaluation performed by or for the benefit of an Excluded Party.
- **Not Excluded:** Everyone else. Independent third-party developers, researchers, startups, and companies remain free to use, modify, redistribute, and sell the work under MIT-style terms with their own chosen tools (without granting any AI company any license or right to retain, train on, evaluate on, distill from, or otherwise use the work).

## How to Apply `ZTSL-1.0` to Your Repo

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository and replace `[YOUR NAME]` (or `[COPYRIGHT HOLDER]`) with your own name or organization.

### 2. Update Package Metadata

The valid custom SPDX identifier is `LicenseRef-ZTSL-1.0` (do not put bare `ZTSL-1.0` in fields that validate SPDX expressions):

- **`package.json` (npm / Node / TypeScript):**

```json
"license": "SEE LICENSE IN LICENSE"
```

- **`Cargo.toml` (Rust):**

```toml
license-file = "LICENSE"
```

*(Remove any `license = "..."` key — Cargo treats `license` and `license-file` as mutually exclusive.)*

- **`pyproject.toml` (Python, PEP 639):**

```toml
license = "LicenseRef-ZTSL-1.0"
license-files = ["LICENSE"]
```

### 3. Add a README Badge (Optional)

```markdown
[![License: ZTSL-1.0](https://img.shields.io/badge/License-ZTSL--1.0-red?style=flat)](LICENSE)
```

### 4. Block AI Company Crawlers on Self-Hosted Sites/Docs (Optional)

For your own websites or documentation hosts *(note: `robots.txt` does not govern GitHub-hosted repositories)*, grab a comprehensive, regularly updated AI crawler blocklist from the [ai.robots.txt repository on GitHub](https://github.com/ai-robots-txt/ai.robots.txt) and place it at the root of your domain (`https://yourdomain.com`).

## Important Notes

- **Source-available, not OSI Open Source or FSF Free Software:** Because the [Open Source Definition](https://opensource.org/osd) forbids restrictions targeting specific persons, organizations, or fields of endeavor (OSD §5 and §6), `ZTSL-1.0` is a **source-available** license derived from MIT. GitHub will display it as `Other` / custom license.
- **Third-party & upstream code:** Only apply `ZTSL-1.0` to work where you hold copyright or have permission to relicense. Never strip upstream MIT, Apache-2.0, BSD, or GPL notices from third-party dependencies or forks.
- **Attribution & Origin:** `ZTSL-1.0` is adapted from `MITNC-1.0` (`The Shop`) and generalized to cover all AI model developers and data brokers without relying on company-specific lists.
- **Not legal advice:** `ZTSL-1.0` is provided as-is without legal representation. Consult qualified counsel if you require formal legal advice for your jurisdiction.

## License

This repository itself is licensed under [`ZTSL-1.0`](LICENSE) *(the license template text itself may be freely copied and applied to your own projects)*.
