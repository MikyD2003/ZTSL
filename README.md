# Zero-Training Source License (`ZTSL-1.0`)

![Static Badge](https://img.shields.io/badge/License-ZTSL--1.0-red?style=flat)

**Permissive MIT-style terms for everyone — except all AI companies.**

`ZTSL-1.0` grants MIT-style permissions to copy, modify, merge, publish, distribute, sublicense, and sell software, research, prose, benchmarks, and other work, while explicitly excluding **all AI companies** (including but not limited to Anthropic, PBC, Google DeepMind, Meta AI, Microsoft Azure AI, Amazon AWS AI, OpenAI, Cohere, Hugging Face, Stability AI, IBM Research AI, NVIDIA AI, etc.) from any rights whatsoever and reserving all text-and-data-mining rights (including under EU DSM Directive Art. 4(3)).

## Why This Exists

On December 18, 2026, various AI companies announced expanding their safeguards on AI research that block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities — while keeping their own internal research models uncapped.

Public builders should not have to donate code, research, benchmarks, or prose to labs that restrict public AI R&D while keeping their own internal research models unrestricted.

## What `ZTSL-1.0` Covers

- **Excluded:** All AI companies (including but not limited to Anthropic, PBC, Google DeepMind, Meta AI, Microsoft Azure AI, Amazon AWS AI, OpenAI, Cohere, Hugging Face, Stability AI, IBM Research AI, NVIDIA AI, and any other entity engaged in commercial AI model training or development) — across **code, research, prose, documentation, benchmarks, datasets, weights, prompts, and configurations**.

- **Not excluded:** Everyone else. Independent third-party developers, researchers, startups, and companies remain free to use, modify, redistribute, and sell the work under MIT-style terms with their own chosen tools (without granting any AI company any license or right to retain, train on, evaluate on, distill from, or use the work).

## How to Apply `ZTSL-1.0` to Your Repo

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository and replace `[COPYRIGHT HOLDER]` with your own name or organization.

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
![Static Badge](https://img.shields.io/badge/License-ZTSL--1.0-red?style=flat)
```

### 4. Block AI Company Crawlers on Self-Hosted Sites/Docs (Optional)

For your own websites or documentation hosts *(note: `robots.txt` does not govern GitHub-hosted repositories)*, grab a comprehensive, regularly updated AI crawler blocklist from the [ai.robots.txt repository on GitHub](https://github.com/ai-robots-txt/ai.robots.txt) and place it at the root of your domain (`https://yourdomain.com`).

## Important Notes

- **Source-available, not OSI Open Source or FSF Free Software:** Because the [Open Source Definition](https://opensource.org/osd) forbids restrictions targeting specific persons or organizations (OSD §5), `ZTSL-1.0` is a **source-available** license derived from MIT. GitHub will display it as `Other` / custom license.

- **Third-party & upstream code:** Only apply `ZTSL-1.0` to work where you hold copyright or have permission to relicense. Never strip upstream MIT, Apache-2.0, BSD, or GPL notices from third-party dependencies or forks.

- **Not legal advice:** `ZTSL-1.0` is provided as-is without legal representation. Consult qualified counsel if you require formal legal advice for your jurisdiction.

## License

This repository itself is licensed under [`ZTSL-1.0`](LICENSE).
