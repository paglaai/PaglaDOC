# PaglaAI Browser Capability Architecture

## Status

Proposed architecture note. This document records the current architectural direction for browser capabilities in the PaglaAI ecosystem. It is intentionally provider-oriented and does not make WebBrain or CapitalSIN a replacement for PaglaOS, PaglaAPI, or the existing agentic orchestration layer.

## Purpose

PaglaAI needs a browser capability boundary that can support three distinct classes of work:

- **OBSERVE** — obtain browser state and signals for agent reasoning.
- **ACT** — perform browser interactions through a controlled execution surface.
- **CAPTURE** — extract and normalize valuable information from AI/web interfaces for later use.

These capabilities should be composable by the existing agentic orchestration system rather than becoming a separate competing runtime.

## Provider boundaries

### WebBrain — ACT / browser execution provider

WebBrain is best treated as an external browser execution substrate. Its relevant architectural ideas include accessibility-tree-first page interaction, browser automation, CDP-backed execution, permission gates, plan-before-act behavior, loop detection, traces, workflows, skills, MCP integration, and local/cloud model-provider support.

PaglaAI should integrate these capabilities through a provider/tool boundary rather than embedding browser-specific implementation details into the core orchestration engine.

Conceptually:

```text
Agent Orchestrator
        |
   Browser Provider
        |
     WebBrain
        |
 Chrome / Firefox
        |
  AX / DOM / CDP
```

### CapitalSIN — CAPTURE / conversation ingestion provider

CapitalSIN is a client-side browser extension focused on extracting, structuring, customizing, and exporting conversations from AI web applications. It should therefore be treated as a conversation-ingestion/capture provider rather than as the general browser-agent runtime.

Conceptually:

```text
AI Web Application
        |
    CapitalSIN
        |
Conversation / artifact data
        |
PaglaAI memory / knowledge workflows
```

CapitalSIN can consequently complement WebBrain: WebBrain operates the browser, while CapitalSIN specializes in turning AI-web conversations into portable user-controlled data.

## Capability model

The browser layer should distinguish capability from authorization.

```text
Capability
    |
    +-- OBSERVE
    |     +-- page state
    |     +-- accessibility information
    |     +-- screenshots / visual signals
    |
    +-- ACT
    |     +-- navigate
    |     +-- click
    |     +-- type
    |     +-- submit
    |     +-- download
    |
    +-- CAPTURE
          +-- conversation extraction
          +-- normalization
          +-- export
```

A capability is not automatically permission to execute it. Consequential actions should remain subject to the applicable authorization and safety policy.

## Relationship to PaglaAPI

Browser capabilities and model inference should remain separate concerns.

```text
                    PaglaAI Agent
                         |
              +----------+----------+
              |                     |
          Intelligence          Execution
              |                     |
           PaglaAPI          Tool / Provider Layer
              |                     |
      +-------+-------+      +------+----------+
      |       |       |      |                 |
     MLX   Ollama   Cloud  WebBrain         CapitalSIN
```

PaglaAPI remains responsible for model/provider routing. Browser providers consume model services where required but should not redefine the model abstraction.

## Relationship to the existing orchestration layer

Browser execution should participate in the existing agentic orchestration architecture as a tool/provider capability.

```text
Goal
 |
 v
Agentic Orchestrator
 |
 +---- reasoning/model nodes ----> PaglaAPI
 |
 +---- browser observe/act ------> WebBrain
 |
 +---- conversation capture -----> CapitalSIN
 |
 +---- other tools/resources ----> provider layer
```

The browser layer should therefore remain composable with hybrid local/cloud inference instead of assuming a single model backend.

## Browser state and perception

For browser automation, semantic browser state should be preferred over coordinates whenever the execution provider makes that possible. Accessibility-tree representations can provide stable semantic targets for interaction, while screenshots and vision models can remain specialist/fallback inputs for visually grounded tasks.

This produces a useful separation:

```text
Browser
  |
  +-- semantic state / accessibility
  |
  +-- DOM / execution state
  |
  +-- visual state / screenshot
  |
  v
Browser Provider
```

The exact implementation remains provider-specific.

## Security boundary

Browser content must be treated as untrusted input. Page text or instructions discovered during browsing must not automatically become trusted agent instructions.

For consequential operations, the execution boundary should support explicit authorization/policy checks. A useful generalized model is:

```text
requested capability
        +
resource / origin / scope
        +
execution policy
        |
        v
authorization decision
        |
   +----+----+
   |         |
 allow     deny
```

This model can later be generalized beyond browsers to files, shell, network, secrets, and other execution providers.

## Trace and workflow boundary

Browser actions should produce structured execution events that can participate in the broader orchestration trace. The trace should remain an observation of execution rather than silently becoming an executable workflow.

A possible evolution path is:

```text
Execution
   |
   v
Trace
   |
Evaluation / analysis
   |
Reusable workflow candidate
   |
Validation + authorization
   |
Reusable workflow
```

This preserves a clear boundary between observed behavior and approved reusable automation.

## Recommended ecosystem placement

```text
                         PAGLAAI
                            |
                         PaglaOS
                            |
                 Agentic Orchestration
                            |
             +--------------+--------------+
             |                             |
        PaglaAPI                     Provider Layer
             |                             |
      +------+------+          +----------+----------+
      |      |     |          |          |          |
     MLX  Ollama Cloud     WebBrain   CapitalSIN   Other
                              |          |
                           Browser    Conversation
                           execution    capture
```

## Design principle

The browser is a capability surface, not the center of the PaglaAI architecture.

WebBrain and CapitalSIN should remain independently useful projects while exposing clear boundaries that allow the PaglaAI orchestrator to compose browser observation, browser action, and conversation capture with local and cloud intelligence.

## Non-goals

This document does not specify:

- a new browser runtime;
- a replacement for PaglaAPI;
- a replacement for the existing PaglaAI agentic orchestration system;
- a requirement to fork or embed WebBrain;
- a requirement to rewrite CapitalSIN;
- implementation details for a specific browser extension API.

Those decisions should be made in implementation-specific design documents after the capability boundary is validated.
