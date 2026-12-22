<div align="center">

# CAML

**Corpus Article Markup Language**

A human-readable markdown superset for authoring beautiful, interactive legal articles and knowledge bases.

[![Storybook](https://img.shields.io/badge/Storybook-Live_Demo-ff4785?logo=storybook&logoColor=white)](https://open-source-legal.github.io/os-legal-caml/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![CI](https://github.com/Open-Source-Legal/os-legal-caml/actions/workflows/ci.yml/badge.svg)](https://github.com/Open-Source-Legal/os-legal-caml/actions/workflows/ci.yml)

</div>

---

<!-- Hero screenshot of the rendered full article -->
<p align="center">
  <img src="docs/assets/hero-preview.png" alt="CAML rendered article preview" width="800" />
</p>

<p align="center">
  <em>Write like markdown. Render like a publication.</em> ·
  <a href="https://open-source-legal.github.io/os-legal-caml/"><strong>View Interactive Demo →</strong></a>
</p>

---

## Packages

| Package | Description | |
|---------|-------------|-|
| [`@os-legal/caml`](packages/caml) | Zero-dependency parser. Parses `.caml` source into a typed JSON IR. | `npm i @os-legal/caml` |
| [`@os-legal/caml-react`](packages/caml-react) | React renderer with themed components, interactive blocks, and customizable design tokens. | `npm i @os-legal/caml-react` |

## Quick Start

```typescript
import { parseCaml } from "@os-legal/caml";
import { CamlArticle, CamlThemeProvider } from "@os-legal/caml-react";

const doc = parseCaml(camlSource);

<CamlThemeProvider>
  <CamlArticle document={doc} />
</CamlThemeProvider>
```

## Block Types

CAML supports **10 block types** for rich legal articles:

**Content** · Prose · Cards · Pills · Tabs
**Data** · Timeline · Map (US) · Case History · Corpus Stats
**Actions** · CTA · Signup

[See all blocks in the interactive Storybook →](https://open-source-legal.github.io/os-legal-caml/)

## CAML Syntax

```
---
hero:
  title:
    - "Contract Analysis"
    - "{2024 Review}"
  subtitle: A comprehensive regulatory compliance review.
---

::: chapter {#findings, theme: dark}
## Key Findings

Analysis of **1,247 contracts** reveals significant trends.

:::: cards {columns: 2}
- **Force Majeure** | 89% of contracts | #0f766e
  Updated language addressing pandemic and cyber events.

- **Data Protection** | 94% of contracts | #2563eb
  GDPR and CCPA compliance provisions.
::::

:::
```

Chapters use `:::`, blocks inside chapters use `::::`, tab sub-fences use `:::::`.

[Read the full CAML Syntax Guide →](docs/syntax/README.md)

## Part of the Open Source Legal stack

Open-source infrastructure for legal AI. Each project works on its own, and they are built to fit together. CAML is the article format that OpenContracts renders.

| Layer | Project | What it does |
| --- | --- | --- |
| Backend | [OpenContracts](https://github.com/Open-Source-Legal/OpenContracts) | Document backend: ingestion, annotation, permissions, citation graph and agents behind GraphQL, REST and MCP |
| Parse | [Doc Chipper](https://github.com/Open-Source-Legal/doc-chipper) · [Warp-Ingest](https://github.com/Open-Source-Legal/Warp-Ingest) | PDF, DOCX and text in; text, token layout and structure out |
| Word | [Docxodus](https://github.com/JSv4/Docxodus) · [Python-Redlines](https://github.com/JSv4/Python-Redlines) | Render, edit and redline .docx with native tracked changes |
| Extract | [Tabula Razer](https://github.com/Open-Source-Legal/tabula-razer) | Run a fieldset across a corpus and get grounded JSONL per field |
| Data model | [contract-data-model](https://github.com/Open-Source-Legal/contract-data-model) | Token layers, annotations and relationships as Python types and JSON Schema |
| Display | [react-contract-annotate](https://github.com/Open-Source-Legal/react-contract-annotate) | Control-free React viewer and annotator for PDF and DOCX |

Recipe: [give an AI agent Word tracked changes](https://opensource.legal/articles/give-an-agent-word-tracked-changes). More projects and guides at [opensource.legal](https://opensource.legal).

## License

MIT
