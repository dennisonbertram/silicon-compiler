# Repo Practices

## Language & Tools
- Python 3.10+ for all tooling (compiler, quantization, training)
- PyTorch for model training
- Verilog (not SystemVerilog) for generated hardware — maximizes simulator compatibility
- Verilator for simulation, cocotb for Python-based testbenches
- pytest for Python unit tests

## Code Style
- Type hints on all Python functions
- Docstrings on all public functions
- Generated Verilog should be human-readable with clear comments

## Testing
- TDD: write failing test first, then implement
- Every compiler module needs both Python unit tests AND Verilog simulation tests
- Quantization module needs numerical accuracy tests

## Review Process
- Ralph Loop: significant implementations reviewed by GPT-5.4
- 3 consecutive passing reviews required (Security, Correctness, Equivalence)
- Reviews documented in docs/decisions/

## Git
- Conventional commits: feat:, fix:, test:, docs:, refactor:
- Commit after each passing milestone
- No large binary files in git (models saved locally, not committed)
