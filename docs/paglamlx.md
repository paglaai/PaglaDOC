# PaglaMLX

**Apple Silicon Local ML Framework**

PaglaMLX (rebranded from LengtaMLX) is the primary framework for training and running machine learning models locally on Apple Silicon.

## Why MLX?

MLX is designed specifically for Apple Silicon, featuring:
- **Unified Memory**: Efficient sharing of memory between CPU and GPU.
- **Lazy Computation**: Compute only what is needed, when it is needed.
- **Dynamic Graph Construction**: Flexible model building and debugging.

## PaglaMLX Enhancements

PaglaMLX extends the base MLX framework with:
- **Pre-configured Model Zoo**: Optimized versions of Llama, Mistral, and Phi for the M2 Pro.
- **Local Fine-tuning**: Scripts for LoRA and QLoRA fine-tuning within the 16GB RAM ceiling.
- **Inference Server**: A built-in server for serving MLX models via **PaglaAPI**.

## Usage

PaglaMLX is the default engine for all local inference tasks in the AYN4GH0R environment.
