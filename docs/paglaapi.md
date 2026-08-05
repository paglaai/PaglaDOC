# PaglaAPI

**High-Throughput Inference & Router Interfaces**

PaglaAPI acts as the central nervous system of the ecosystem, providing the interfaces for model inference, agent communication, and multi-agent routing.

## Features

- **High-Throughput**: Optimized for low-latency inference requests.
- **Intelligent Routing**: Automatically determines whether to process a request locally via **PaglaMLX** or in the cloud.
- **Standardized Interfaces**: OpenAI-compatible endpoints for seamless integration with existing tools.

## Router Logic

The PaglaAPI router evaluates every request based on:
1. **Complexity**: Does the task require long-context or high-compute models?
2. **Privacy**: Should the data remain within the local AYN4GH0R sandbox?
3. **Hardware State**: Is there enough free memory on the M2 Pro to handle the request locally?

## API Endpoints

PaglaAPI provides a suite of endpoints for:
- Chat Completions
- Embeddings
- Vector Search
- Tool Calling
