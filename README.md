# RISC-16F — Processor Specification

RISC-16F is a small 16-bit RISC processor with an integer ALU and a dedicated FP16 floating-point unit. The core is implemented in SystemVerilog, executes one instruction at a time and uses a multicycle controller. Instruction and data memories are accessed through separate ports.

## 1. Architecture

| Property | Value |
|---|---|
| Data width | 16 bits |
| Instruction width | 16 bits, fixed |
| Integer registers | 8 × 16 bits (`R0`–`R7`), all writable |
| Floating-point registers | 8 × 16 bits (`F0`–`F7`) |
| Program counter | 16 bits; word-addressed |
| Instruction memory | 256 × 16 bits |
| Data memory | 256 × 16 bits |
| Address range | `0x0000`–`0x00FF` in either memory |
| Integer status flags | `Z`, `N`, `C`, `V` |
| Floating-point format | IEEE 754 binary16 (FP16) |
| Execution | Non-pipelined, multicycle FSM |
| Clock | Rising edge |
| Reset | Synchronous, active low |

Memory addresses identify 16-bit words. The instruction and data memories are separate. Integer arithmetic wraps modulo 2^16. There is no cache, pipeline or interrupt support.

## 2. Instruction encoding

Each instruction is exactly 16 bits. The opcode occupies bits `[15:11]`. Unused bits must be zero; an unsupported opcode or a nonzero reserved field causes a fault.

```text
R:  [15:11] opcode | [10:8] dest | [7:5] src1 | [4:2] src2 | [1:0] 00
I:  [15:11] opcode | [10:8] reg  | [7:0] immediate
J:  [15:11] opcode | [10:0] immediate/address
```

In R-type unary instructions, unused register fields are zero. `LD`, `ST`, `FLD` and `FST` use `dest` as the data register and `src1` as the address register; `src2` is zero. In `ROL` and `ROR`, `dest` is both the input value and destination, while `src1` holds the shift count.

`LDI` zero-extends the unsigned 8-bit immediate. `JMP` uses an absolute 8-bit word address stored in the low eight bits of the J-type field, with bits `[10:8]` set to zero. `JZ` uses a signed 8-bit displacement relative to `PC + 1`; the register tested for zero is in the I-type `reg` field. The next sequential instruction is at `PC + 1`.

The complete opcode map is:

| Hex | Instruction | Format | Hex | Instruction | Format |
|---|---|---|---|---|---|
| `00` | ADD | R | `01` | SUB | R |
| `02` | AND | R | `03` | OR | R |
| `04` | XOR | R | `05` | NOT | R |
| `06` | INC | R | `07` | DEC | R |
| `08` | ROL | R | `09` | ROR | R |
| `0A` | MIN | R | `0B` | MAX | R |
| `0C` | ABS | R | `0D` | RAND | R |
| `0E` | LD | R | `0F` | ST | R |
| `10` | LDI | I | `11` | JMP | J |
| `12` | JZ | I | `13` | HALT | J |
| `14` | FADD | R | `15` | FSUB | R |
| `16` | FMUL | R | `17` | FABS | R |
| `18` | FNEG | R | `19` | FLD | R |
| `1A` | FST | R | — | — | — |

Opcodes `0x1B`–`0x1F` are illegal. `HALT` requires its 11-bit payload to be zero.

## 3. Integer instructions

In the descriptions below, `Rd`, `Rs` and `Rt` are integer registers. Arithmetic uses the low 16 bits of the result. `MIN`, `MAX` and `ABS` interpret operands as signed two's-complement values.

| Instruction | Operation |
|---|---|
| `ADD Rd, Rs, Rt` | `Rd = Rs + Rt` |
| `SUB Rd, Rs, Rt` | `Rd = Rs - Rt` |
| `AND Rd, Rs, Rt` | `Rd = Rs & Rt` |
| `OR Rd, Rs, Rt` | `Rd = Rs \| Rt` |
| `XOR Rd, Rs, Rt` | `Rd = Rs ^ Rt` |
| `NOT Rd, Rs` | `Rd = ~Rs` |
| `INC Rd` | `Rd = Rd + 1` |
| `DEC Rd` | `Rd = Rd - 1` |
| `ROL Rd, Rs` | Rotate `Rd` left by `Rs[3:0]` bits |
| `ROR Rd, Rs` | Rotate `Rd` right by `Rs[3:0]` bits |
| `MIN Rd, Rs, Rt` | `Rd = min(Rs, Rt)` (signed) |
| `MAX Rd, Rs, Rt` | `Rd = max(Rs, Rt)` (signed) |
| `ABS Rd, Rs` | `Rd = abs(Rs)` (signed); `abs(0x8000) = 0x8000` |
| `RAND Rd` | Copy the current LFSR value to `Rd`, then advance the LFSR once |
| `LD Rd, [Rs]` | `Rd = DMEM[Rs]` |
| `ST Rs, [Rt]` | `DMEM[Rt] = Rs` |
| `LDI Rd, imm8` | `Rd = zero_extend(imm8)` |
| `JMP addr8` | Set `PC` to the absolute instruction address `addr8` |
| `JZ Rs, offset8` | If `Rs == 0`, set `PC = PC + 1 + sign_extend(offset8)`; otherwise continue sequentially |
| `HALT` | Stop execution until reset |

`RAND` uses a 16-bit Fibonacci LFSR. Its reset seed is `0xACE1`; the update rule is `next = {state[14:0], state[15] ^ state[13] ^ state[12] ^ state[10]}`. The seed is nonzero, and the LFSR is advanced only when a `RAND` instruction completes.

### Integer flags

The flags register contains `Z` (zero), `N` (negative), `C` (carry/borrow) and `V` (signed overflow). Flags are updated only by `ADD`, `SUB`, `INC`, `DEC`, `AND`, `OR`, `XOR`, `NOT`, `ROL`, `ROR`, `MIN`, `MAX` and `ABS`. The remaining instructions preserve the flags.

- `Z = 1` if the 16-bit result is zero; otherwise `0`.
- `N` equals bit 15 of the result.
- `ADD`/`INC`: `C` is carry out of bit 15; `V` indicates signed overflow.
- `SUB`/`DEC`: `C = 1` if an unsigned borrow occurred; `V` indicates signed overflow.
- Logical, rotation, `MIN`, `MAX` and `ABS` instructions clear `C` and `V`.

For `ABS 0x8000`, the result is `0x8000`, `N = 1`, `Z = 0`, `C = 0`, `V = 0`. Flags are internal status outputs and are not directly readable by software in this ISA. `JZ` tests its specified register, not the `Z` flag.

## 4. FP16 instructions

Each FP register contains one 16-bit IEEE 754 binary16 value: 1 sign bit, 5 exponent bits (bias 15) and 10 fraction bits.

| Instruction | Operation |
|---|---|
| `FADD Fd, Fs, Ft` | `Fd = Fs + Ft` |
| `FSUB Fd, Fs, Ft` | `Fd = Fs - Ft` |
| `FMUL Fd, Fs, Ft` | `Fd = Fs * Ft` |
| `FABS Fd, Fs` | Copy `Fs` to `Fd` with sign bit cleared |
| `FNEG Fd, Fs` | Copy `Fs` to `Fd` with sign bit inverted |
| `FLD Fd, [Rs]` | Copy the 16-bit word from `DMEM[Rs]` into `Fd` |
| `FST Fs, [Rt]` | Copy the 16-bit pattern in `Fs` into `DMEM[Rt]` |

Arithmetic uses round-to-nearest, ties-to-even. Normal and subnormal values, signed zeros, infinities and NaNs are supported. An overflow produces signed infinity. Arithmetic operations producing NaN write the canonical quiet NaN `0x7E00`. Invalid arithmetic operations, including `0 × infinity`, produce the same NaN. `FABS` and `FNEG` change only the sign bit, retaining all other bits, including NaN payload bits. Floating-point operations do not modify integer flags. Floating-point exception flags and traps are not implemented.

## 5. Execution and control

The processor executes only one instruction at a time. The FSM controls instruction fetch, decoding, execution, memory access and register write-back.

```text
FETCH -> DECODE -> EXECUTE -> WRITEBACK -> FETCH
                         \-> MEMORY ----/
                         \-> HALTED
                         \-> FAULT
```

| State | Behavior |
|---|---|
| FETCH | Issue an instruction-memory request and wait for its completion |
| DECODE | Capture instruction fields and read operands |
| EXECUTE | Perform ALU/branch operations, calculate an address or run the FPU |
| MEMORY | Complete an LD/ST/FLD/FST access |
| WRITEBACK | Commit register/flag results and update PC |
| HALTED | Remain inactive until reset |
| FAULT | Remain inactive until reset after an illegal instruction or invalid address |

With immediate memory responses, integer ALU, LDI, RAND, jumps and simple FP sign operations take 4 cycles (FETCH, DECODE, EXECUTE, WRITEBACK). Loads and stores take 5 cycles (including MEMORY). `FADD`, `FSUB` and `FMUL` remain in EXECUTE until the FPU completes, so their latency depends on the FPU. A memory wait extends FETCH or MEMORY. `HALT` enters HALTED from EXECUTE without write-back.

The CPU has no branch prediction or pipeline hazards. The next instruction is fetched only after the current instruction completes.

## 6. External interface

| Port | Direction | Width | Description |
|---|---|---|---|
| `clk_i` | input | 1 | Clock |
| `rst_ni` | input | 1 | Active-low synchronous reset |
| `imem_req_o` | output | 1 | Instruction fetch request |
| `imem_addr_o` | output | 16 | Instruction word address |
| `imem_rdata_i` | input | 16 | Instruction word |
| `imem_ready_i` | input | 1 | Instruction request completion |
| `dmem_req_o` | output | 1 | Data-memory request |
| `dmem_we_o` | output | 1 | Write enable for data-memory request |
| `dmem_addr_o` | output | 16 | Data word address |
| `dmem_wdata_o` | output | 16 | Data to write |
| `dmem_rdata_i` | input | 16 | Data returned by memory |
| `dmem_ready_i` | input | 1 | Data request completion |
| `halted_o` | output | 1 | Processor halted |
| `fault_o` | output | 1 | Processor faulted |

A memory transaction completes on a rising edge when `req` and `ready` are both high. For reads, the memory presents valid `rdata` on that edge. For writes, that edge is the single point where the memory accepts the write. When the request is pending, the CPU holds the request and its address and write information stable. Each memory port supports at most one outstanding transaction.

The CPU does not initialize or reset the contents of either memory. Both memories are supplied by the surrounding system or testbench.

## 7. Hardware requirements

These requirements define clocking, reset, interface and control behavior of the RTL.

| ID | Requirement |
|---|---|
| HW-001 | All sequential state changes shall occur on the rising edge of `clk_i`. |
| HW-002 | `rst_ni` shall be active low and sampled synchronously on the rising clock edge. |
| HW-003 | Reset shall take priority over state transitions, register writes, memory operations and FPU completion. |
| HW-004 | While `rst_ni = 0`, both memory request outputs shall be low and no CPU write-enable shall be asserted. |
| HW-005 | On a reset edge, PC shall become zero, the FSM shall return to its initial state, all general-purpose and FP registers shall become zero, the integer flags shall clear and the LFSR shall load `0xACE1`. |
| HW-006 | Reset shall clear `halted_o` and `fault_o`, including when asserted in HALTED or FAULT. |
| HW-007 | The core shall not change instruction or data memory contents as part of reset. |
| HW-008 | A memory request shall remain asserted with stable address, direction and write data until it completes or reset is asserted. |
| HW-009 | Memory completion shall be recognized only on a rising edge with both the corresponding `req` and `ready` high. |
| HW-010 | Read data shall be captured only when its memory transaction completes. |
| HW-011 | The processor shall not issue a second request on a memory port while a previous request on that port is pending. |
| HW-012 | The processor shall not fetch another instruction while an earlier instruction is still executing or waiting for memory/FPU completion. |
| HW-013 | Each store instruction shall cause at most one completed data-memory write. |
| HW-014 | While waiting for memory or the FPU, PC and committed register values shall remain unchanged. |
| HW-015 | Register and flag write enables shall only be asserted during WRITEBACK. Each register update shall occur at most once per instruction; stores are committed separately at the data-memory handshake. |
| HW-016 | The FPU shall receive a start event only once per FP arithmetic instruction, and its operands and operation code shall remain stable until completion. |
| HW-017 | A pending FPU operation shall prevent write-back and the next instruction fetch until its result is valid. |
| HW-018 | In HALTED and FAULT, the CPU shall generate no memory requests, register writes or LFSR updates. |
| HW-019 | Illegal encodings and addresses outside `0x0000`–`0x00FF` shall enter FAULT without performing the offending instruction's register or memory write. |
| HW-020 | Reset shall cancel any unfinished instruction or CPU-side memory/FPU request without committing it. A memory write already completed before reset cannot be undone. |

## 8. RTL modules

| Module | Responsibility |
|---|---|
| `cpu_top.sv` | Core integration and external ports |
| `control_fsm.sv` | Multicycle instruction sequencing |
| `decoder.sv` | Instruction fields and opcode decoding |
| `pc_unit.sv` | PC register, next address and address validation |
| `regfile.sv` | Integer register bank |
| `fp_regfile.sv` | FP16 register bank |
| `alu.sv` | Integer operations and flags |
| `fpu.sv` | FP16 operation control and result interface |
| `fp16_addsub.sv` | FP16 addition and subtraction |
| `fp16_mul.sv` | FP16 multiplication |
| `lfsr.sv` | Pseudorandom number generation |
| `memory_if.sv` | Instruction and data memory handshake |

The main RTL is synthesizable SystemVerilog. Basic standalone testbenches and short test programs are kept separately from the RTL. The instruction encodings, FP16 behavior, interfaces and hardware requirements in this document define the implementation contract.
