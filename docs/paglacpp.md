# PaglaCPP

**Native Metal Performance Layer**

PaglaCPP provides the C++ bindings and native performance optimizations required to unlock the full potential of Apple Silicon's GPU and Neural Engine.

## Native Performance

By moving critical paths to C++, PaglaCPP reduces overhead and enables direct interaction with the **Metal** framework.

- **C++ Bindings**: High-performance wrappers for ML models.
- **Metal Performance Shaders (MPS)**: Optimized kernels for matrix multiplication and neural network operations.
- **Memory Mapping**: Efficient loading of large model weights without exceeding the 16GB RAM limit.

## Key Components

- **Metal Bridge**: A dedicated layer for dispatching compute tasks to the M2 Pro GPU.
- **Native Allocators**: Custom memory management to ensure zero-copy data transfer between CPU and GPU.
- **Optimization Suite**: Tools for quantizing models to 4-bit or 8-bit to fit within hardware constraints.
