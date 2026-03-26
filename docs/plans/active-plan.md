# Active Plan: Silicon Compiler v0.1

## Overview
Build end-to-end neural network → Verilog compiler, targeting a 3-layer MLP on MNIST.

## Milestones

### M1: Training & Quantization ← CURRENT
- [ ] Train 3-layer MLP (784→64→32→10) on MNIST in PyTorch
- [ ] Achieve >95% accuracy
- [ ] Build INT8 quantization module (symmetric per-tensor quantization)
- [ ] Verify quantized model accuracy stays >93%
- [ ] Export quantized weights in structured format

### M2: Verilog Code Generator
- [ ] Design the hardware architecture (dataflow, pipelining)
- [ ] Implement MAC (multiply-accumulate) unit generator
- [ ] Implement ReLU activation in hardware (just check MSB for signed int)
- [ ] Implement weight ROM generator (hardcode weights as Verilog wire assignments)
- [ ] Implement layer interconnect generator
- [ ] Implement top-level module generator
- [ ] Generate complete Verilog for the MNIST MLP

### M3: Simulation
- [ ] Install and configure Verilator
- [ ] Write cocotb testbench that feeds MNIST test images
- [ ] Run simulation and capture outputs
- [ ] Build automated test harness

### M4: Verification
- [ ] Compare hardware sim outputs vs PyTorch outputs on 1000 test images
- [ ] Measure accuracy match rate
- [ ] Document any discrepancies and root causes
- [ ] Write final verification report

## Architecture Decision Records
- **Quantization**: INT8 symmetric per-tensor (simplest, well-understood)
- **Weight encoding**: Verilog wire assignments (not ROM blocks) for first version
- **Activation**: ReLU only (MSB check for signed integers — zero hardware cost)
- **Simulation**: Verilator (30x faster than Icarus) + cocotb (Python testbenches)

## Risks
1. Fixed-point arithmetic precision loss may cause accuracy drop >5%
2. Generated Verilog may be too large for practical simulation
3. Quantization edge cases (overflow, saturation) need careful handling
