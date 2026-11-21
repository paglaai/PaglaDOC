<p align="center">
  <a href="https://github.com/paglaai/PaglaDOC">
    <img src="https://raw.githubusercontent.com/paglaai/PaglaDOC/main/brand/pagladoc-wordmark.svg" alt="PaglaDOC Wordmark" width="460">
  </a>
</p>

<p align="center">
  <strong>Fern-Powered Sovereign Documentation Authority, OpenAPI Specifications, and SDK Contract Engine.</strong>
</p>

<p align="center">
  <a href="https://paglaai.docs.buildwithfern.com"><img src="https://img.shields.io/badge/Fern_Docs-Live_Portal-6B7EFF?style=flat-square&logo=fern" alt="Fern Docs"></a>
  <a href="https://github.com/paglaai/PaglaDOC/actions"><img src="https://img.shields.io/badge/OpenAPI_3.0-Production_SSOT-0A0A0B?style=flat-square" alt="OpenAPI 3.0"></a>
  <a href="https://github.com/paglaai/PaglaDOC/releases"><img src="https://img.shields.io/badge/version-2.2.0-0A0A0B?style=flat-square" alt="Version 2.2.0"></a>
  <a href="https://github.com/paglaai/PaglaDESIGN"><img src="https://img.shields.io/badge/DesignDNA-Locked_(D--024)-0A0A0B?style=flat-square" alt="DesignDNA Locked"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-0A0A0B?style=flat-square" alt="License MIT"></a>
</p>

---

## Overview

**PaglaDOC** is the centralized documentation authority and API contract compiler for the PaglaAI sovereign ecosystem. Built on **Fern**, PaglaDOC turns OpenAPI 3.0 specifications and structured Markdown into a multi-audience developer portal, machine-readable agent context, and production-ready SDK contracts.

It serves as the definitive source of truth for all PaglaAI inference protocols, router endpoints, and system architectures.

```
                 ┌────────────────────────────────────────┐
                 │         PaglaDOC Fern Engine           │
                 │  OpenAPI 3.0 • Markdown Documentation  │
                 └───────────────────┬────────────────────┘
                                     │
         ┌───────────────────────────┴───────────────────────────┐
         ▼                                                       ▼
┌──────────────────────────────┐              ┌──────────────────────────────┐
│     Human Documentation      │              │    Machine / Agent Context   │
│   Fern Hosted Web Portal     │              │    OpenAPI JSON & FastMCP    │
└──────────────┬───────────────┘              └──────────────────────────────┘
               │
               ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                          Unified API Specifications                        │
│         /v1/chat/completions  •  /v1/models  •  /v1/embeddings             │
└────────────────────────────────────────────────────────────────────────────┘
```

## Core Capabilities

- **Compiles Complete API Specs**: Generates human-friendly interactive documentation directly from canonical OpenAPI 3.0 specifications.
- **Documents All 9 Products**: Provides deep technical guides for PaglaSPACE, PaglaDESIGN, PaglaMLX, PaglaGPT, PaglaROUTER, PaglaDOC, PaglaEXTENSION, B3K4R, and PaglaSHELL.
- **Enforces DesignDNA Styling**: Deploys docs with pure Obsidian dark mode (`#0A0A0B`), Cobalt accents (`#6B7EFF`), and Pagla Sans typography.
- **Maintains SDK Parity**: Keeps client definitions in continuous synchronization with active runtime backends.

## Quick Start

Preview the documentation portal locally:

```bash
# Install dependencies
npm install

# Run Fern documentation preview
npm run docs:preview

# Compile production documentation
npm run build:docs
```

## Architecture & Tech Stack

| Layer | Component | Specification |
| :--- | :--- | :--- |
| **Compiler Engine** | Fern API | Multi-audience documentation generation |
| **API Contract** | OpenAPI 3.0.3 | Canonical `fern/openapi.yml` |
| **Navigation SSOT** | Fern YAML | Modular tree configuration in `fern/docs.yml` |
| **Deployment** | Vercel / Fern Cloud | Automated CI/CD edge publishing |

## DesignDNA & Ecosystem Authority

PaglaDOC inherits all design standards directly from [PaglaDESIGN](https://github.com/paglaai/PaglaDESIGN). Color tokens, font families, and code highlight palettes are locked to the ecosystem DesignDNA.

## Security & Fail-Closed Policy

All API contracts documented in PaglaDOC mandate **Bearer Token Authentication**, sanitized error payloads, and strict transport security (TLS 1.3).

## Ecosystem Directory

| Repository | Role | Surface Link |
| :--- | :--- | :--- |
| **[PaglaSPACE](https://github.com/paglaai/PaglaSPACE)** | Sovereign Web Gateway & Showcase | [www.paglaai.space](https://www.paglaai.space) |
| **[PaglaDESIGN](https://github.com/paglaai/PaglaDESIGN)** | Canonical Design Authority & FastMCP | [paglaai.github.io/pagladesign](https://paglaai.github.io/pagladesign) |
| **[PaglaMLX](https://github.com/paglaai/PaglaMLX)** | Apple Silicon Local MLX Inference | [paglaai.space/products/paglamlx.html](https://www.paglaai.space/products/paglamlx.html) |
| **[PaglaGPT](https://github.com/paglaai/PaglaGPT)** | Sovereign AI Architect & Reasoner | [paglaai.space/products/paglagpt.html](https://www.paglaai.space/products/paglagpt.html) |
| **[PaglaROUTER](https://github.com/paglaai/PaglaROUTER)** | Fail-Closed LLM Load Balancer & Proxy | [paglaai.space/products/](https://www.paglaai.space/products/) |
| **[PaglaDOC](https://github.com/paglaai/PaglaDOC)** | Fern Documentation & OpenAPI Engine | [paglaai.docs.buildwithfern.com](https://paglaai.docs.buildwithfern.com) |
| **[PaglaEXTENSION](https://github.com/paglaai/PaglaEXTENSION)** | Ambient Browser Companion & Sidecar | [paglaai.space/products/](https://www.paglaai.space/products/) |
| **[B3K4R](https://github.com/paglaai/B3K4R)** | Autonomous Agent & Workflow Daemon | [paglaai.space/products/](https://www.paglaai.space/products/) |


## Communications & Inquiries

PaglaAI enforces strictly segmented, dedicated communication channels for operational integrity and privacy:

| Channel | Dedicated Address | Scope & Handling |
| :--- | :--- | :--- |
| **Technical & Product** | `info@paglaai.space` | General developer inquiries, runtime integration, and feedback. |
| **Legal & Compliance** | `legal@paglaai.space` | Licensing, terms of service, IP governance, and compliance. |
| **Security & Disclosure** | `security@paglaai.space` | Vulnerability disclosures, cryptographic review, and audit findings. |
| **Systems & Operations** | `ops@paglaai.space` | Edge infrastructure, routing availability, and deployment health. |
| **Parent Entity (AYNAGHOR)** | `PaglaAI@aynaghor.space` | Organizational leadership, ecosystem charter, and core directives. |
| **Executive Office** | `SecondSON@aynaghor.space` | Strategic architecture, sovereign identity, and high-altitude review. |


## License

PaglaDOC is open-source software licensed under the **[MIT License](./LICENSE)**.

---

<p align="center">
  <sub>© 2026 AYNAGHOR. PaglaDOC is part of the PaglaAI ecosystem. Every surface inherits from here.</sub>
</p>
