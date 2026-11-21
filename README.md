# PaglaDOC

> Fern-powered documentation platform and architectural authority delivering the five pillars of the PaglaAI ecosystem.

---

## What is PaglaDOC?

PaglaDOC is the canonical technical documentation platform for the **PaglaAI** ecosystem, developed under **AYNAGHOR** (The House of Mirror).

It is not simply a static documentation website.

It is a multi-surface documentation engine powered by the **Fern** documentation framework and continuous Vercel deployment. PaglaDOC publishes authoritative technical specifications, architectural decision records (ADRs), API contracts, and operating guides across three primary audience surfaces: human developers (interactive web), autonomous machines (structured JSON, OpenAPI, and MCP bundles), and systems architects (governance and audit views).

Every protocol, interface contract, and core specification across PaglaAI is formally documented here.

---

## Purpose

The purpose of this repository is to provide a single, version-controlled source of truth for all PaglaAI technical specifications.

This repository governs:

- The Five Pillars of the PaglaAI Architecture:
  1. **PaglaOS** — Foundational system specifications and operating principles.
  2. **PaglaAPI** — Universal inference routing protocols and API schemas.
  3. **PaglaCPP** — Native C++ bindings and Metal acceleration specifications.
  4. **PaglaMLX** — Local Apple Silicon model execution and memory management.
  5. **PaglaMTP** — Multi-Token Prediction protocols and speculative decoding models.
- Hardware Constraints & 16GB Unified-Memory Specifications (`hardware.md`)
- Autonomous Browser Agent Capabilities & Sandboxing (`browser-capability.md`)
- Multi-Agent Orchestration & Dispatch Protocols (`orchestration.md`)
- Fern Documentation Configuration, API Schemas, and Vercel Deployment

---

## Ecosystem

PaglaDOC serves as the central knowledge engine across the entire PaglaAI stack:

- **PaglaSPACE** — Surfaces documentation links and guides to developers at `/docs/`.
- **PaglaDESIGN** — Provides the typography, layout standards, and Audience Renderer contracts.
- **PaglaMLX** — Specifications for local MLX serving and memory constraints are authored here.
- **PaglaROUTER** — Documents gateway routing algorithms, error taxonomies, and sliding-window logic.
- **PaglaGPT** — Consumes PaglaDOC specifications as foundational ground truth for architectural reasoning.
- **PaglaSHELL** — Supplies CLI reference manuals and multi-agent dispatch guides.

---

## Design Philosophy

PaglaDOC adheres strictly to **PaglaDESIGN** and the **DesignDNA** doctrine:

- **Audience Renderer Architecture:** Documentation is authored once and rendered appropriately for humans (Fern), machines (MCP/JSON), and architects (ADR/RFC).
- **Precision Over Fluff:** Technical specifications are exact, measurable, and free of marketing exaggeration.
- **Design-First Hierarchy:** Concepts move logically from overarching vision to exact interface parameters.
- **Living Specifications:** Code implementations must match documented contracts; discrepancies are treated as defects.

---

## Repository Structure

```
PaglaDOC/

README.md                  — repository purpose, architecture, and documentation guide
LICENSE                    — MIT license
package.json               — documentation dependencies and build scripts
vercel.json                — Vercel edge deployment configuration

fern/                      — Fern documentation generator definitions
  fern.config.json         — Fern project configuration and theme settings
  generators.yml           — documentation generator and output pipelines
  definition/              — OpenAPI specifications and API endpoint models

docs/                      — core architectural documentation
  index.md                 — documentation hub and ecosystem overview
  paglaos.md               — PaglaOS system architecture and kernel contracts
  paglaapi.md              — PaglaAPI schema and inference protocols
  paglacpp.md              — PaglaCPP native acceleration and Metal bindings
  paglamlx.md              — PaglaMLX Apple Silicon execution guidelines
  paglamtp.md              — PaglaMTP Multi-Token Prediction protocols
  hardware.md              — Apple Silicon hardware constraints and memory ceilings
  browser-capability.md    — autonomous browser agent sandboxing and capabilities
  orchestration.md         — multi-agent orchestration and dispatch mechanisms

.github/workflows/         — automated deployment workflows
  deploy.yml               — Fern build and Vercel deployment pipeline
```

---

## Workflow

Documentation authoring follows the standard PaglaAI lifecycle:

```
Vision
    ↓
Research
    ↓
Documentation
    ↓
Design
    ↓
Review
    ↓
Prototype
    ↓
Implementation
```

All documentation changes must be peer-reviewed and verified against live code implementations.

---

## Quickstart

### Prerequisites

- Node.js ≥ 20
- Fern CLI (`npm install -g fern-api`)

### Local Documentation Development

```bash
# Clone the repository
git clone https://github.com/paglaai/PaglaDOC.git
cd PaglaDOC

# Install dependencies
npm install

# Run the Fern local preview server
npx fern docs dev
```

The documentation preview will launch locally, allowing real-time editing of Markdown files and OpenAPI definitions.

---

## Governance & License

PaglaDOC is developed and maintained by **AYNAGHOR** (The House of Mirror) for the PaglaAI ecosystem.

Released under the **MIT License**.
