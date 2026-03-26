# Silicon Compiler

**A neural network to hardware compiler.** Takes a trained PyTorch model and outputs synthesizable Verilog with hardcoded weights — no GPU needed for inference.

Inspired by [Taalas](https://taalas.com/the-path-to-ubiquitous-ai/) and [Karpathy's autoresearch](https://github.com/karpathy/autoresearch).

## What This Does

1. Train a neural network in PyTorch
2. Quantize weights to INT8 fixed-point
3. Compile the model graph + weights into synthesizable Verilog
4. Simulate with Verilator and verify outputs match PyTorch

## Current Target

3-layer MLP on MNIST (784→64→32→10, ~52K parameters) as proof of concept.

## Stack

| Component | Tool |
|-----------|------|
| Training | PyTorch |
| Quantization | Custom INT8 (built here) |
| Compiler | Python → Verilog code generator |
| Simulation | Verilator + cocotb |
| Verification | Bit-accurate comparison vs PyTorch |

## Project Structure

- `src/compiler/` — Core compiler: model graph → Verilog generation
- `src/quantization/` — Float32 → INT8 fixed-point conversion
- `src/training/` — PyTorch model training
- `src/simulation/` — Verilator testbenches and verification
- `generated/` — Output Verilog files
- `models/` — Saved trained models and weights
- `docs/` — Research, plans, decisions

## Milestones

- **M1**: Train MLP, export weights, build INT8 quantization
- **M2**: Build Verilog code generator (MAC units, ReLU, weight ROMs, pipelining)
- **M3**: Simulate in Verilator, feed MNIST inputs, get classifications
- **M4**: Verify hardware sim matches PyTorch inference

## License

MIT
