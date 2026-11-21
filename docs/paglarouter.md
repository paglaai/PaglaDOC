# PaglaROUTER

**The Fail-Closed LLM Load Balancer & Intelligent Inference Gateway**

PaglaROUTER provides ultra-low latency, OpenAI-compatible model routing and failover across local Apple Silicon engines (PaglaMLX) and federated upstream providers.

## Key Capabilities

- **OpenAI-Compatible Endpoints**: `/v1/chat/completions`, `/v1/models`, `/v1/embeddings`.
- **Latency & Cost Optimization**: Dynamic routing choosing local Metal GPU when memory allows, failing over gracefully.
- **Fail-Closed Security**: Token sanitization, zero plain-text leaks, and strict telemetry counters.

---
*API Specs: [paglaai.docs.buildwithfern.com](https://paglaai.docs.buildwithfern.com).*
