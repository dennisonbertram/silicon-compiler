# Current Intent

## What We're Building
A **neural network to hardware compiler** ("Silicon Compiler") that takes a trained PyTorch model and compiles it into synthesizable Verilog with hardcoded weights. The generated hardware is a fixed-function inference accelerator — no GPU, no general-purpose CPU, just pure hardwired logic that runs the model.

## Why
This is the core technology behind companies like Taalas ($200M raised). By converting model weights directly into silicon, you get ~10x improvements in speed, cost, and power efficiency over GPU inference. We're building the open-source version of this compiler.

## Approach
- **Inspired by Taalas**: Model-specific hardwired chips with weights baked into silicon
- **Inspired by Karpathy's autoresearch**: Iterative autonomous experimentation — the AI agent proposes changes, runs experiments, measures results, and iterates
- **Ralph Loop reviews**: Every significant implementation gets reviewed by GPT-5.4 from security, correctness, UX, and equivalence perspectives

## Current Target
Proof of concept: 3-layer MLP on MNIST (784→64→32→10) compiled to Verilog and verified in Verilator simulation.

## Success Criteria
- Generated Verilog simulates correctly in Verilator
- Hardware simulation output matches PyTorch inference output (within INT8 quantization tolerance)
- End-to-end pipeline: `train → quantize → compile → simulate → verify`
