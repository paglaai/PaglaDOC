# Hardware & Environment

The **AYN4GH0R Local Sandbox** is optimized for Apple Silicon, balancing ambitious technical ideation against realistic hardware boundaries.

## Hardware Profile

| Component | Specification |
| :--- | :--- |
| **CPU** | Apple M2 Pro (10-core: 6 Performance / 4 Efficiency) |
| **Memory** | 16 GB Unified Memory |
| **Architecture** | Apple Silicon (ARM64) |

## Local Tooling

The environment leverages a suite of local tools designed for high-performance ML workloads:

- **LM Studio**: For local LLM inference and experimentation.
- **Vector Admin**: Management interface for vector databases and embeddings.
- **Apple Silicon MLX**: The core framework for local machine learning on Metal.

## Execution Constraints

All local operations must strictly adhere to the **16 GB Unified RAM ceiling**. This includes:
- Local model loading and inference.
- Memory-mapped allocations.
- C++ bindings and Metal buffers.

PaglaAI intelligently routes tasks between **Cloud Orchestration** (for high-compute needs) and **Local AYN4GH0R Metal** (for privacy and low-latency local execution).
