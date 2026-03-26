# Neural Network to Hardware (RTL/Verilog) Compilation Landscape

**Date**: 2026-03-26
**Status**: Research complete

---

## 1. Existing Open-Source Tools

### Tier 1: Production-Grade Frameworks

#### hls4ml (Fast Machine Learning)
- **Repo**: [github.com/fastmachinelearning/hls4ml](https://github.com/fastmachinelearning/hls4ml)
- **Approach**: Converts Keras/PyTorch models into HLS (High Level Synthesis) code, which is then synthesized to Verilog/VHDL by vendor tools (Vivado HLS, Quartus HLS, Catapult HLS)
- **Current version**: v1.3.0 (2025)
- **Origin**: CERN/Fermilab for ultra-low-latency particle physics triggers
- **Strengths**: Mature, well-documented, active community, supports multiple HLS backends, handles quantization-aware training integration
- **Limitations**: Indirect path to Verilog (goes through HLS intermediate), requires vendor HLS tools for final RTL generation
- **Model support**: Dense, Conv1D/2D, pooling, batch norm, various activations, recurrent layers
- **Key paper**: [arxiv.org/html/2512.01463v1](https://arxiv.org/html/2512.01463v1)

#### FINN / FINN+ (AMD/Xilinx)
- **Repo**: [github.com/Xilinx/finn](https://github.com/Xilinx/finn)
- **Extended**: [github.com/eki-project/finn-plus](https://github.com/eki-project/finn-plus) (adds transformer/attention support)
- **Approach**: ONNX model input, streamlining transforms to simplify QNN, then generates streaming HLS library calls producing dataflow-style FPGA architectures
- **Strengths**: True dataflow architecture (each layer is a dedicated compute unit with streaming connections), excellent for binary/ternary/low-bit networks, generates per-network-customized accelerators
- **Limitations**: Xilinx-specific, best suited for heavily quantized networks (1-4 bit), Docker-based workflow
- **Docs**: [finn.readthedocs.io](https://finn.readthedocs.io/)

#### NVDLA (NVIDIA Deep Learning Accelerator)
- **Repo**: [github.com/nvdla/hw](https://github.com/nvdla/hw)
- **Approach**: Open-source configurable neural network accelerator IP written directly in Verilog
- **Architecture**: Modular design with configurable MAC arrays (up to 2048 8-bit MACs or 1024 16-bit MACs)
- **Includes**: RTL (Verilog), C-model, testbench, compiler, and runtime software stack
- **Strengths**: Complete SoC-ready IP with compiler that maps networks to hardware, industry-standard quality
- **Limitations**: General-purpose accelerator (not model-specific hardwired), NVIDIA has deprioritized maintenance
- **Note**: This is a parameterized accelerator template, not a model-to-RTL compiler. The model runs as instructions on the hardware.

#### TVM VTA (Versatile Tensor Accelerator)
- **Repo**: [github.com/apache/tvm-vta](https://github.com/apache/tvm-vta)
- **Approach**: Open hardware accelerator design + full compiler stack (TVM). Exposes RISC-like ISA for tensor operations.
- **Architecture**: Two-level ISA (high-level CISC for DMA/operators, low-level RISC for matrix ops). 256-PE accelerator fits on low-cost Zynq FPGA at 100MHz.
- **Strengths**: End-to-end stack from PyTorch/TF down to FPGA bitstream, behavioral simulator included
- **Limitations**: Also a general-purpose accelerator (programmable, not hardwired per model)

### Tier 2: Direct Model-to-Verilog Compilers

#### NNgen
- **Repo**: [github.com/NNgen/nngen](https://github.com/NNgen/nngen)
- **Approach**: **Directly generates Verilog HDL** from a neural network model definition. Outputs Verilog RTL text files or IP-XACT packages.
- **Backend**: Uses Veriloggen (Python-based hardware abstraction) for code generation
- **Generates**: Complete hardware including parallel processing elements, on-chip memories, on-chip network, DMA controller, and control circuits
- **Strengths**: True direct-to-Verilog compilation, no HLS intermediate step, fully customizable
- **Limitations**: Smaller community, less mature than hls4ml/FINN
- **This is the closest open-source analog to what Taalas does**

#### AccDNN (IBM)
- **Repo**: [github.com/IBM/AccDNN](https://github.com/IBM/AccDNN)
- **Approach**: Converts Caffe-trained DNNs directly to Verilog HDL with auto design space exploration
- **Supported layers**: Convolution, max pooling, fully connected, batch normalization
- **Architecture**: Each layer generates a customized Verilog module; pipelining is balanced across layers
- **Limitations**: Caffe-only (outdated framework), limited layer support

### Tier 3: Chisel/Scala-Based Generators

#### DANA (Dynamically Allocated Neural Network Accelerator)
- **Repo**: [github.com/bu-icsg/dana](https://github.com/bu-icsg/dana)
- **Approach**: Chisel3 implementation of a fully connected NN accelerator, integrates with RISC-V Rocket as a custom coprocessor
- **Generates**: Verilog via Chisel3/FIRRTL compilation

#### CONNA (Configurable Matrix Multiplication Engine)
- **Approach**: Parameterizable matrix multiplication engine in Chisel for neural network acceleration
- **Integration**: Works with RISC-V MCU

### Tier 4: Academic/Reference Implementations
- **cnn_open**: [github.com/lulinchen/cnn_open](https://github.com/lulinchen/cnn_open) - Hand-written Verilog CNN
- **MNIST Verilog NN**: [github.com/AmirAbaskohi/Hardware-implementation-of-Neural-Network-for-MNIST-using-verilog](https://github.com/AmirAbaskohi/Hardware-implementation-of-Neural-Network-for-MNIST-using-verilog)
- **OpenEye**: [github.com/Learning-Chips-Lab/OpenEye](https://github.com/Learning-Chips-Lab/OpenEye) - Efficient neural network inference accelerator

---

## 2. Key Technical Challenges

### 2.1 Fixed-Point Quantization

**The problem**: Neural networks train in float32, but hardware benefits enormously from lower-precision integer/fixed-point math.

**Common approaches**:
- **Post-training quantization (PTQ)**: Convert trained float32 weights to int8/int4 after training. Simple but lossy.
- **Quantization-aware training (QAT)**: Simulate quantization during training so the model learns to be robust to it. Better accuracy.
- **Binary/Ternary networks**: Extreme quantization to 1-2 bits. Enables massive hardware simplification (XNORs instead of multipliers).

**Fixed-point representation**: A Q(m,n) format where m = integer bits, n = fractional bits. For example, Q8.8 gives 16-bit values with 8 fractional bits. Common choices:
- **INT8** (8-bit integer): Standard for efficient inference, well-supported by all tools
- **INT4** (4-bit): Aggressive but increasingly popular (Taalas uses 3-bit/6-bit proprietary format)
- **Binary (1-bit)**: FINN specializes in this; replaces multiplies with XNOR+popcount

**Key insight**: The quantization format choice dominates both hardware complexity and model accuracy. An 8-bit multiplier is 4x smaller than a 16-bit multiplier in silicon area.

### 2.2 Hardware Representation of Neural Network Operations

#### Matrix Multiplication (the core operation)
- **Systolic arrays**: Grid of processing elements that pass data to neighbors (Google TPU style). Efficient for large matmuls.
- **Spatial parallelism**: Instantiate N multiply-accumulate (MAC) units in parallel, each computing one output element.
- **Time-multiplexed**: Reuse a smaller number of MACs across multiple computations (saves area, costs latency).

#### Activation Functions

| Function | Hardware Approach | Complexity |
|----------|------------------|------------|
| **ReLU** | Simple comparator: `output = (input > 0) ? input : 0` | Trivial - single mux |
| **GELU** | Piecewise linear approximation (PWL) with ~4-8 segments, or lookup table | Moderate |
| **Softmax** | Requires exponentiation and division. PWL approximation for exp(), followed by normalization. Often uses log-domain tricks. | High |
| **Sigmoid/Tanh** | Lookup table (256-1024 entries) or PWL approximation | Moderate |
| **LayerNorm** | Requires mean, variance computation, division. Can share hardware with softmax. | High |

**Key technique**: Piecewise linear (PWL) approximation replaces complex nonlinear functions with a few linear segments. A LUT stores segment slopes and offsets. Hardware cost: one multiplier + one adder + small ROM.

**Shift-add optimization**: For extreme efficiency, multiplications in activation approximations can be replaced with shift-and-add operations, eliminating multiplier hardware entirely.

#### Normalization Layers
- Batch norm can be folded into preceding linear layer weights at inference time (no runtime cost)
- Layer norm requires runtime computation of mean/variance -- typically implemented with accumulator trees and a division unit (or reciprocal LUT)

### 2.3 Hardcoding Weights into RTL

**Four main approaches**:

1. **Wire assignments / Parameters** (truly hardwired):
   ```verilog
   // Weights as Verilog parameters - synthesized as constant wires
   parameter signed [7:0] W0 = 8'sd42;
   parameter signed [7:0] W1 = -8'sd17;
   assign product = input * W0;  // Synthesizer optimizes constant multiply
   ```
   **Advantage**: The synthesizer can optimize constant multiplications into shift-add networks, dramatically reducing area. A multiply by a constant is much cheaper than a general multiplier.

2. **ROM tables** (initialized memory):
   ```verilog
   reg [7:0] weight_rom [0:1023];
   initial $readmemh("weights.hex", weight_rom);
   ```
   **Advantage**: Clean separation of weights from logic, easy to update. Synthesizes to block RAM on FPGAs.

3. **Mask ROM** (Taalas approach):
   Weights are physically encoded in metal layer patterns during fabrication. The data is permanently fixed. Achieves DRAM-level density (~1 transistor per multi-bit value) without the power cost of DRAM refresh.

4. **Generate statements** (compile-time unrolling):
   ```verilog
   genvar i;
   generate
     for (i = 0; i < N_WEIGHTS; i = i + 1) begin
       assign partial[i] = input * WEIGHT_TABLE[i];
     end
   endgenerate
   ```

**For simulation/FPGA prototyping**: ROM tables (`$readmemh`) are the most practical.
**For ASIC hardwiring**: Wire assignments / parameters let the synthesis tool maximize optimization.

### 2.4 Pipelining and Dataflow Architectures

**Layer-level pipelining**: Each neural network layer is a pipeline stage. Data streams from layer to layer. All layers active simultaneously on different inputs. Throughput = 1 inference per pipeline-stage latency.

**Operator-level pipelining**: Within a single MAC unit, the multiply and accumulate are separate pipeline stages. Increases clock frequency at the cost of latency.

**Dataflow architecture** (FINN's approach): Each layer is a dedicated streaming compute unit. Data flows through FIFOs between layers. No global controller needed -- each unit operates independently when input data is available. This is the gold standard for inference throughput.

**Folding**: Trade-off between parallelism and area. A "fully unrolled" implementation instantiates every MAC needed for the entire network (maximum throughput, maximum area). "Folded" implementations reuse hardware across time steps (lower throughput, smaller area).

---

## 3. Simulation Tools

### Verilator (Recommended for NN accelerators)
- **Website**: [veripool.org/verilator](https://www.veripool.org/verilator/)
- **Type**: Cycle-accurate simulator that compiles Verilog/SystemVerilog to multithreaded C++/SystemC
- **Speed**: ~30x faster than event-driven simulators like Icarus Verilog
- **Best for**: Large synthesizable designs like neural network accelerators where simulation speed matters
- **Limitations**: Only supports synthesizable subset of Verilog (no behavioral `$display` delays, etc.)
- **Used by**: OpenEye, NNgen, and many accelerator projects

### Icarus Verilog
- **Type**: Full event-driven Verilog simulator
- **Speed**: Slower but supports full Verilog language including behavioral constructs
- **Best for**: Small designs, testbenches with complex behavioral code, quick prototyping
- **Used by**: Many academic projects, good for initial development

### Other Options
- **GHDL**: Open-source VHDL simulator (relevant if using VHDL output from HLS tools)
- **cocotb**: Python-based testbench framework that works with both Verilator and Icarus Verilog. Excellent for writing NN inference testbenches in Python.
- **GTKWave**: Open-source waveform viewer, pairs with all simulators above

### Recommendation

**Use Verilator + cocotb** for neural network accelerator development:
- Verilator gives you the simulation speed needed for running full inference passes
- cocotb lets you write testbenches in Python, making it trivial to load test vectors from NumPy, compare against PyTorch reference outputs, etc.
- This combination is used by several open-source accelerator projects

---

## 4. Smallest Viable Target Model

### Option A: Binary/Quantized MLP on MNIST (Recommended starting point)

**Architecture**: 784 -> 64 -> 32 -> 10 (3-layer MLP)

| Metric | Estimate |
|--------|----------|
| Parameters | 784x64 + 64x32 + 32x10 = ~52,800 |
| At INT8 | ~52 KB of weights |
| At binary (1-bit) | ~6.5 KB of weights |
| MACs per inference | ~52,800 |
| Expected accuracy | 95-97% (INT8), 92-95% (binary) |
| Verilog complexity | ~500-2000 lines (depending on parallelism) |
| FPGA resources | ~5K-20K LUTs on a small FPGA |

**Why this is ideal**: Well-understood problem, tiny model, easy to validate correctness, and there are multiple reference implementations on GitHub.

**Reference**: Cornell ECE 5760 student project implemented a CNN MNIST classifier on FPGA -- their report at [people.ece.cornell.edu](https://people.ece.cornell.edu/land/courses/ece5760/FinalProjects/s2022/zx83_kh548_ys566/final_report.html) provides excellent practical guidance.

### Option B: Tiny Transformer (More ambitious)

**Architecture**: 2-layer transformer with embedding dim 64, 2 heads, vocab 256 (character-level)

| Metric | Estimate |
|--------|----------|
| Parameters | ~100K-200K |
| At INT8 | ~100-200 KB of weights |
| Key challenges | Softmax, layer norm, attention mechanism all need hardware |
| Verilog complexity | ~5,000-15,000 lines |
| FPGA resources | ~50K-150K LUTs |

**Why harder**: Requires implementing softmax (exp + division), layer normalization, and the attention mechanism (Q*K^T scaling, masking). Each of these is a significant hardware design effort.

### Option C: Tiny CNN (Middle ground)

**Architecture**: 2 conv layers (8 and 16 filters, 3x3) + 1 FC layer, on MNIST or CIFAR-10 subset

| Metric | Estimate |
|--------|----------|
| Parameters | ~10K-50K |
| Key advantage | Convolutions have high data reuse (weight sharing) |
| Verilog complexity | ~1,000-5,000 lines |

### Recommended Path
1. Start with Option A (MLP on MNIST) using INT8 quantization and ROM-based weights
2. Use Verilator + cocotb for simulation
3. Compare inference results against PyTorch reference
4. Then graduate to Option B or C

---

## 5. The Taalas Approach

### Company Background
- **Founded**: 2023 in Canada
- **Founders**: Ljubisa Bajic and Drago Ignjatovic (both ex-Tenstorrent founders, previously AMD, Bajic also ex-NVIDIA)
- **Funding**: $200M+ raised (including $169M round announced Feb 2026)
- **Team size**: 24 people
- **Development cost**: ~$30M for first product
- **Patents**: 14 filed under Ljubisa Bajic

### HC1 Chip Specifications
- **Process**: TSMC N6 (6nm)
- **Die size**: 815 mm2 (nearly H100-sized)
- **Transistors**: ~53 billion
- **Model**: Llama 3.1 8B hardwired
- **Quantization**: Proprietary 3-bit data + 6-bit parameters (first gen); HC2 will use standard FP4
- **Performance**: ~17,000 tokens/sec per user
- **Power**: ~200W per card
- **Comparison**: vs. H200 (~230 tok/s), Cerebras (~1,936 tok/s), Groq (~609 tok/s)

### Core Technical Innovation

**"The model IS the chip"** -- instead of running a model on general-purpose compute, the model's computation graph is physically instantiated in silicon.

#### Key architectural elements:

1. **Mask ROM Recall Fabric**: Model weights are permanently encoded in metal layer patterns during fabrication. One transistor stores a 4-bit parameter AND performs the associated multiplication. This achieves DRAM-level density without DRAM's power overhead.

2. **SRAM Recall Fabric**: Paired with the mask ROM for dynamic data (KV cache, LoRA fine-tuning weights). This is the only reprogrammable part.

3. **Two-Mask Customization**: Of the ~100 metal layers in the chip, only the top 2 are customized per model. The base die (with all compute logic, SRAM, I/O) is fabricated in advance. Swapping models means changing 2 photomasks, not redesigning the chip.

4. **Foundry-Optimal Workflow**: From receiving model weights to deployable PCIe cards in ~2 months. The "compiler" translates a model's computational graph directly into physical chip layout (the 2 custom metal layers).

5. **Radical Simplification**: No HBM, no advanced packaging, no 3D stacking, no liquid cooling, no high-speed I/O. By eliminating the memory wall entirely (weights are in the silicon itself), they remove the most expensive and power-hungry components.

### What We Can Infer About Their Compiler

While Taalas keeps compiler details proprietary, the approach likely involves:

1. **Model ingestion**: Accept PyTorch model + weights
2. **Quantization**: Convert to their 3-bit/6-bit format (with quality-aware optimization)
3. **Computation graph mapping**: Map each layer/operation to physical compute units on the base die
4. **Weight placement**: Encode quantized weights as metal layer via patterns (mask ROM)
5. **Dataflow routing**: Configure the interconnect between compute units via the second custom metal layer
6. **Physical layout generation**: Output GDSII for the 2 custom masks, ready for TSMC fabrication

### Limitations and Trade-offs
- **Model-locked**: Each chip runs exactly one model. Cannot be reprogrammed for a different architecture.
- **Quality loss**: 3-bit quantization causes measurable accuracy degradation vs. FP16 GPU inference
- **Update cycle**: New model version requires new chip fabrication (2 months + manufacturing)
- **LoRA only**: Fine-tuning limited to LoRA adapters stored in SRAM

### Roadmap
- **Spring 2026**: Mid-sized reasoning model chip
- **Winter 2026**: HC2 platform with standard FP4, supporting up to 20B parameter models

---

## 6. Summary and Recommendations

### For building a "model to Verilog" compiler:

| Goal | Best Starting Tool |
|------|--------------------|
| Quick prototype, FPGA target | **hls4ml** (most mature, HLS intermediate) |
| Direct Verilog generation | **NNgen** (Python-based, generates Verilog directly) |
| Ultra-quantized binary networks | **FINN/FINN+** (optimized for 1-4 bit) |
| Reference accelerator architecture | **NVDLA** (complete Verilog IP, industry quality) |
| Full stack including compiler | **TVM VTA** (compiler + hardware) |

### Key insight from the landscape:

The gap between existing open-source tools and what Taalas does is significant. Existing tools either:
- Generate HLS that requires vendor tools to become Verilog (hls4ml, FINN)
- Generate a general-purpose accelerator where the model runs as software (NVDLA, VTA)
- Generate direct Verilog but are limited in scope (NNgen, AccDNN)

**No existing open-source tool takes "PyTorch model + weights" and outputs "complete synthesizable Verilog with hardcoded weights and optimized dataflow."** This is the gap that a new project could fill.

The most promising starting point would be NNgen's approach (direct Python-to-Verilog generation) combined with FINN's dataflow architecture philosophy and hls4ml's quantization-aware training integration.

---

## Sources

- [hls4ml GitHub](https://github.com/fastmachinelearning/hls4ml)
- [hls4ml Paper (2025)](https://arxiv.org/html/2512.01463v1)
- [FINN GitHub](https://github.com/Xilinx/finn)
- [FINN+ GitHub](https://github.com/eki-project/finn-plus)
- [NNgen GitHub](https://github.com/NNgen/nngen)
- [AccDNN GitHub (IBM)](https://github.com/IBM/AccDNN)
- [NVDLA](https://nvdla.org/)
- [TVM VTA GitHub](https://github.com/apache/tvm-vta)
- [DANA (Chisel NN Accelerator)](https://github.com/bu-icsg/dana)
- [OpenEye Accelerator](https://github.com/Learning-Chips-Lab/OpenEye)
- [Cornell MNIST FPGA Project](https://people.ece.cornell.edu/land/courses/ece5760/FinalProjects/s2022/zx83_kh548_ys566/final_report.html)
- [Verilator](https://www.veripool.org/verilator/)
- [Taalas Homepage](https://taalas.com/)
- [Taalas HC1 - Heise](https://www.heise.de/en/news/AI-inference-cast-in-silicon-Taalas-announces-HC1-chip-11185112.html)
- [Taalas - Next Platform](https://www.nextplatform.com/2026/02/19/taalas-etches-ai-models-onto-transistors-to-rocket-boost-inference/)
- [Taalas Blog](https://taalas.com/the-path-to-ubiquitous-ai/)
- [Hardware Softmax/GELU Approximation](https://arxiv.org/html/2402.10118v2)
- [GELU Integer Trick](https://cahuja1992.github.io/20gelu)
