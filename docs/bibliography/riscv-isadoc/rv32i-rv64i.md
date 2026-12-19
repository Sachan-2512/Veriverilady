# RV32I, RV64I Instructions

[Volver al índice](../RISC-V_Instruction_Set_Specifications.md)

> Referencia de terceros de msyksphinz, convertida a Markdown bajo [CC BY 4.0](LICENSE).
> Revisión: [`916e8a3`](https://github.com/msyksphinz-self/riscv-isadoc/tree/916e8a35c48753d5655f3e20cbcaf4598f01fb6c). Importada el 2026-12-17.
> Se conservan el inglés, el orden, las descripciones y el pseudocódigo originales.
> Los SVG se copian sin modificaciones; las tablas de bits se derivan de las definiciones WaveDrom originales.

**Alcance:** este archivo reproduce únicamente el capítulo 1 del sitio. El título agrupa instrucciones de distintas extensiones y niveles de privilegio; no debe interpretarse como una lista exclusiva de la ISA base RV32I actual. Las instrucciones adicionales del capítulo 2, «RV64I Instructions», no están incluidas.

**Uso para estudiar:** el pseudocódigo de la fuente es una referencia simplificada y puede contener omisiones o erratas. Para resolver discrepancias, consultar la especificación oficial enlazada en el índice. Las explicaciones propias se documentarán aparte.

## Índice de instrucciones

- [lui](#lui)
- [auipc](#auipc)
- [addi](#addi)
- [slti](#slti)
- [sltiu](#sltiu)
- [xori](#xori)
- [ori](#ori)
- [andi](#andi)
- [slli](#slli)
- [srli](#srli)
- [srai](#srai)
- [add](#add)
- [sub](#sub)
- [sll](#sll)
- [slt](#slt)
- [sltu](#sltu)
- [xor](#xor)
- [srl](#srl)
- [sra](#sra)
- [or](#or)
- [and](#and)
- [fence](#fence)
- [fence.i](#fencei)
- [csrrw](#csrrw)
- [csrrs](#csrrs)
- [csrrc](#csrrc)
- [csrrwi](#csrrwi)
- [csrrsi](#csrrsi)
- [csrrci](#csrrci)
- [ecall](#ecall)
- [ebreak](#ebreak)
- [sret](#sret)
- [mret](#mret)
- [wfi](#wfi)
- [sfence.vma](#sfencevma)
- [lb](#lb)
- [lh](#lh)
- [lw](#lw)
- [lbu](#lbu)
- [lhu](#lhu)
- [sb](#sb)
- [sh](#sh)
- [sw](#sw)
- [jal](#jal)
- [jalr](#jalr)
- [beq](#beq)
- [bne](#bne)
- [blt](#blt)
- [bge](#bge)
- [bltu](#bltu)
- [bgeu](#bgeu)

## lui

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_lui)

load upper immediate.

**Encoding**

![Codificación de lui](images/lui.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:12 | `imm[31:12]` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x37` | opcode |

**Format**

```text
lui rd,imm
```

**Description**

Build 32-bit constants and uses the U-type format. LUI places the U-immediate value in the top 20 bits of the destination register rd, filling in the lowest 12 bits with zeros.

**Implementation**

```text
x[rd] = sext(immediate[31:12] << 12)
```

## auipc

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_auipc)

add upper immediate to pc

**Encoding**

![Codificación de auipc](images/auipc.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:12 | `imm[31:12]` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x17` | opcode |

**Format**

```text
auipc rd,imm
```

**Description**

Build pc-relative addresses and uses the U-type format. AUIPC forms a 32-bit offset from the 20-bit U-immediate, filling in the lowest 12 bits with zeros, adds this offset to the pc, then places the result in register rd.

**Implementation**

```text
x[rd] = pc + sext(immediate[31:12] << 12)
```

## addi

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_addi)

add immediate

**Encoding**

![Codificación de addi](images/addi.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11: 0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x0` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x13` | opcode |

**Format**

```text
addi rd,rs1,imm
```

**Description**

Adds the sign-extended 12-bit immediate to register rs1. Arithmetic overflow is ignored and the result is simply the low XLEN bits of the result. ADDI rd, rs1, 0 is used to implement the MV rd, rs1 assembler pseudo-instruction.

**Implementation**

```text
x[rd] = x[rs1] + sext(immediate)
```

## slti

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_slti)

set less than immediate

**Encoding**

![Codificación de slti](images/slti.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11: 0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x2` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x13` | opcode |

**Format**

```text
slti rd,rs1,imm
```

**Description**

Place the value 1 in register rd if register rs1 is less than the signextended immediate when both are treated as signed numbers, else 0 is written to rd.

**Implementation**

```text
x[rd] = x[rs1] <s sext(immediate)
```

## sltiu

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_sltiu)

**Encoding**

![Codificación de sltiu](images/sltiu.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11: 0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x3` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x13` | opcode |

**Format**

```text
sltiu rd,rs1,imm
```

**Description**

Place the value 1 in register rd if register rs1 is less than the immediate when both are treated as unsigned numbers, else 0 is written to rd.

**Implementation**

```text
x[rd] = x[rs1] <u sext(immediate)
```

## xori

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_xori)

**Encoding**

![Codificación de xori](images/xori.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11: 0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x4` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x13` | opcode |

**Format**

```text
xori rd,rs1,imm
```

**Description**

Performs bitwise XOR on register rs1 and the sign-extended 12-bit immediate and place the result in rd Note, "XORI rd, rs1, -1" performs a bitwise logical inversion of register rs1(assembler pseudo-instruction NOT rd, rs)

**Implementation**

```text
x[rd] = x[rs1] ^ sext(immediate)
```

## ori

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_ori)

**Encoding**

![Codificación de ori](images/ori.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11: 0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x6` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x13` | opcode |

**Format**

```text
ori rd,rs1,imm
```

**Description**

Performs bitwise OR on register rs1 and the sign-extended 12-bit immediate and place the result in rd

**Implementation**

```text
x[rd] = x[rs1] | sext(immediate)
```

## andi

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_andi)

**Encoding**

![Codificación de andi](images/andi.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11: 0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x7` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x13` | opcode |

**Format**

```text
andi rd,rs1,imm
```

**Description**

Performs bitwise AND on register rs1 and the sign-extended 12-bit immediate and place the result in rd

**Implementation**

```text
x[rd] = x[rs1] & sext(immediate)
```

## slli

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_slli)

**Encoding**

![Codificación de slli](images/slli.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x0` |  |
| 24:20 | `shamt` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x1` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x13` | opcode |

**Format**

```text
slli rd,rs1,shamt
```

**Description**

Performs logical left shift on the value in register rs1 by the shift amount held in the lower 5 bits of the immediate In RV64, bit-25 is used to shamt[5].

**Implementation**

```text
x[rd] = x[rs1] << shamt
```

## srli

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_srli)

**Encoding**

![Codificación de srli](images/srli.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x00` |  |
| 24:20 | `shamt` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x5` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x13` | opcode |

**Format**

```text
srli rd,rs1,shamt
```

**Description**

Performs logical right shift on the value in register rs1 by the shift amount held in the lower 5 bits of the immediate In RV64, bit-25 is used to shamt[5].

**Implementation**

```text
x[rd] = x[rs1] >>u shamt
```

## srai

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_srai)

**Encoding**

![Codificación de srai](images/srai.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x20` |  |
| 24:20 | `shamt` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x5` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x13` | opcode |

**Format**

```text
srai rd,rs1,shamt
```

**Description**

Performs arithmetic right shift on the value in register rs1 by the shift amount held in the lower 5 bits of the immediate In RV64, bit-25 is used to shamt[5].

**Implementation**

```text
x[rd] = x[rs1] >>s shamt
```

## add

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_add)

**Encoding**

![Codificación de add](images/add.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x00` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x0` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x33` | opcode |

**Format**

```text
add rd,rs1,rs2
```

**Description**

Adds the registers rs1 and rs2 and stores the result in rd. Arithmetic overflow is ignored and the result is simply the low XLEN bits of the result.

**Implementation**

```text
x[rd] = x[rs1] + x[rs2]
```

## sub

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_sub)

**Encoding**

![Codificación de sub](images/sub.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x30` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x0` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x33` | opcode |

**Format**

```text
sub rd,rs1,rs2
```

**Description**

Subs the register rs2 from rs1 and stores the result in rd. Arithmetic overflow is ignored and the result is simply the low XLEN bits of the result.

**Implementation**

```text
x[rd] = x[rs1] - x[rs2]
```

## sll

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_sll)

**Encoding**

![Codificación de sll](images/sll.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x00` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x1` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x33` | opcode |

**Format**

```text
sll rd,rs1,rs2
```

**Description**

Performs logical left shift on the value in register rs1 by the shift amount held in the lower 5 bits of register rs2.

**Implementation**

```text
x[rd] = x[rs1] << x[rs2]
```

## slt

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_slt)

**Encoding**

![Codificación de slt](images/slt.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x00` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x2` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x33` | opcode |

**Format**

```text
slt rd,rs1,rs2
```

**Description**

Place the value 1 in register rd if register rs1 is less than register rs2 when both are treated as signed numbers, else 0 is written to rd.

**Implementation**

```text
x[rd] = x[rs1] <s x[rs2]
```

## sltu

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_sltu)

**Encoding**

![Codificación de sltu](images/sltu.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x00` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x3` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x33` | opcode |

**Format**

```text
sltu rd,rs1,rs2
```

**Description**

Place the value 1 in register rd if register rs1 is less than register rs2 when both are treated as unsigned numbers, else 0 is written to rd.

**Implementation**

```text
x[rd] = x[rs1] <u x[rs2]
```

## xor

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_xor)

**Encoding**

![Codificación de xor](images/xor.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x00` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x4` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x33` | opcode |

**Format**

```text
xor rd,rs1,rs2
```

**Description**

Performs bitwise XOR on registers rs1 and rs2 and place the result in rd

**Implementation**

```text
x[rd] = x[rs1] ^ x[rs2]
```

## srl

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_srl)

**Encoding**

![Codificación de srl](images/srl.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x00` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x5` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x33` | opcode |

**Format**

```text
srl rd,rs1,rs2
```

**Description**

Logical right shift on the value in register rs1 by the shift amount held in the lower 5 bits of register rs2

**Implementation**

```text
x[rd] = x[rs1] >>u x[rs2]
```

## sra

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_sra)

**Encoding**

![Codificación de sra](images/sra.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x20` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x5` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x33` | opcode |

**Format**

```text
sra rd,rs1,rs2
```

**Description**

Performs arithmetic right shift on the value in register rs1 by the shift amount held in the lower 5 bits of register rs2

**Implementation**

```text
x[rd] = x[rs1] >>s x[rs2]
```

## or

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_or)

**Encoding**

![Codificación de or](images/or.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x00` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x6` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x33` | opcode |

**Format**

```text
or rd,rs1,rs2
```

**Description**

Performs bitwise OR on registers rs1 and rs2 and place the result in rd

**Implementation**

```text
x[rd] = x[rs1] | x[rs2]
```

## and

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_and)

**Encoding**

![Codificación de and](images/and.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x00` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x7` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x33` | opcode |

**Format**

```text
and rd,rs1,rs2
```

**Description**

Performs bitwise AND on registers rs1 and rs2 and place the result in rd

**Implementation**

```text
x[rd] = x[rs1] & x[rs2]
```

## fence

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_fence)

**Encoding**

![Codificación de fence](images/fence.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:28 | `fm` |  |
| 27:24 | `pred` |  |
| 23:20 | `succ` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x0` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x0f` | opcode |

**Format**

```text
fence pred, succ
```

**Description**

Used to order device I/O and memory accesses as viewed by other RISC-V harts and external devices or coprocessors. Any combination of device input (I), device output (O), memory reads ®, and memory writes (W) may be ordered with respect to any combination of the same. Informally, no other RISC-V hart or external device can observe any operation in the successor set following a FENCE before any operation in the predecessor set preceding the FENCE.

**Implementation**

```text
Fence(pred, succ)
```

## fence.i

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_fence_i)

**Encoding**

![Codificación de fence.i](images/fence.i.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11:0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x1` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x0f` | opcode |

**Format**

```text
fence.i
```

**Description**

Provides explicit synchronization between writes to instruction memory and instruction fetches on the same hart.

**Implementation**

```text
Fence(Store, Fetch)
```

## csrrw

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_csrrw)

atomic read/write CSR.

**Encoding**

![Codificación de csrrw](images/csrrw.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `csr` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x1` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
csrrw rd,offset,rs1
```

**Description**

Atomically swaps values in the CSRs and integer registers. CSRRW reads the old value of the CSR, zero-extends the value to XLEN bits, then writes it to integer register rd. The initial value in rs1 is written to the CSR. If rd=x0, then the instruction shall not read the CSR and shall not cause any of the side effects that might occur on a CSR read.

**Implementation**

```text
t = CSRs[csr]; CSRs[csr] = x[rs1]; x[rd] = t
```

## csrrs

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_csrrs)

atomic read and set bits in CSR.

**Encoding**

![Codificación de csrrs](images/csrrs.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `csr` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x2` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
csrrs rd,offset,rs1
```

**Description**

Reads the value of the CSR, zero-extends the value to XLEN bits, and writes it to integer register rd. The initial value in integer register rs1 is treated as a bit mask that specifies bit positions to be set in the CSR. Any bit that is high in rs1 will cause the corresponding bit to be set in the CSR, if that CSR bit is writable. Other bits in the CSR are unaffected (though CSRs might have side effects when written).

**Implementation**

```text
t = CSRs[csr]; CSRs[csr] = t | x[rs1]; x[rd] = t
```

## csrrc

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_csrrc)

atomic read and clear bits in CSR.

**Encoding**

![Codificación de csrrc](images/csrrc.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `csr` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x3` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
csrrc rd,offset,rs1
```

**Description**

Reads the value of the CSR, zero-extends the value to XLEN bits, and writes it to integer register rd. The initial value in integer register rs1 is treated as a bit mask that specifies bit positions to be cleared in the CSR. Any bit that is high in rs1 will cause the corresponding bit to be cleared in the CSR, if that CSR bit is writable. Other bits in the CSR are unaffected.

**Implementation**

```text
t = CSRs[csr]; CSRs[csr] = t &∼x[rs1]; x[rd] = t
```

## csrrwi

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_csrrwi)

**Encoding**

![Codificación de csrrwi](images/csrrwi.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `csr` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x5` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
csrrwi rd,offset,uimm
```

**Description**

Update the CSR using an XLEN-bit value obtained by zero-extending a 5-bit unsigned immediate (uimm[4:0]) field encoded in the rs1 field.

**Implementation**

```text
x[rd] = CSRs[csr]; CSRs[csr] = zimm
```

## csrrsi

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_csrrsi)

**Encoding**

![Codificación de csrrsi](images/csrrsi.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `csr` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x6` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
csrrsi rd,offset,uimm
```

**Description**

Set CSR bit using an XLEN-bit value obtained by zero-extending a 5-bit unsigned immediate (uimm[4:0]) field encoded in the rs1 field.

**Implementation**

```text
t = CSRs[csr]; CSRs[csr] = t | zimm; x[rd] = t
```

## csrrci

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_csrrci)

**Encoding**

![Codificación de csrrci](images/csrrci.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `csr` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x7` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
csrrci rd,offset,uimm
```

**Description**

Clear CSR bit using an XLEN-bit value obtained by zero-extending a 5-bit unsigned immediate (uimm[4:0]) field encoded in the rs1 field.

**Implementation**

```text
t = CSRs[csr]; CSRs[csr] = t &∼zimm; x[rd] = t
```

## ecall

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_ecall)

**Encoding**

![Codificación de ecall](images/ecall.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `0x0` |  |
| 19:15 | `0x0` |  |
| 14:12 | `0x0` |  |
| 11:7 | `0x0` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
ecall
```

**Description**

Make a request to the supporting execution environment. When executed in U-mode, S-mode, or M-mode, it generates an environment-call-from-U-mode exception, environment-call-from-S-mode exception, or environment-call-from-M-mode exception, respectively, and performs no other operation.

**Implementation**

```text
RaiseException(EnvironmentCall)
```

## ebreak

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_ebreak)

**Encoding**

![Codificación de ebreak](images/ebreak.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `0x1` |  |
| 19:15 | `0x0` |  |
| 14:12 | `0x0` |  |
| 11:7 | `0x0` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
ebreak
```

**Description**

Used by debuggers to cause control to be transferred back to a debugging environment. It generates a breakpoint exception and performs no other operation.

**Implementation**

```text
RaiseException(Breakpoint)
```

## sret

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_sret)

**Encoding**

![Codificación de sret](images/sret.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x08` |  |
| 24:20 | `0x2` |  |
| 19:15 | `0x0` |  |
| 14:12 | `0x0` |  |
| 11:7 | `0x0` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
sret
```

**Description**

Return from traps in S-mode, and SRET copies SPIE into SIE, then sets SPIE.

**Implementation**

```text
ExceptionReturn(User)
```

## mret

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_mret)

**Encoding**

![Codificación de mret](images/mret.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x18` |  |
| 24:20 | `0x2` |  |
| 19:15 | `0x0` |  |
| 14:12 | `0x0` |  |
| 11:7 | `0x0` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
mret
```

**Description**

Return from traps in M-mode, and MRET copies MPIE into MIE, then sets MPIE.

**Implementation**

```text
ExceptionReturn(Machine)
```

## wfi

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_wfi)

wait for interrupt.

**Encoding**

![Codificación de wfi](images/wfi.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x08` |  |
| 24:20 | `0x5` |  |
| 19:15 | `0x0` |  |
| 14:12 | `0x0` |  |
| 11:7 | `0x0` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
wfi
```

**Description**

Provides a hint to the implementation that the current hart can be stalled until an interrupt might need servicing. Execution of the WFI instruction can also be used to inform the hardware platform that suitable interrupts should preferentially be routed to this hart. WFI is available in all privileged modes, and optionally available to U-mode. This instruction may raise an illegal instruction exception when TW=1 in mstatus.

**Implementation**

```text
while (noInterruptsPending) idle
```

## sfence.vma

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_sfence_vma)

**Encoding**

![Codificación de sfence.vma](images/sfence.vma.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `0x09` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x0` |  |
| 11:7 | `0x0` |  |
| 6:0 | `0x73` | opcode |

**Format**

```text
sfence.vma rs1,rs2
```

**Description**

Guarantees that any previous stores already visible to the current RISC-V hart are ordered before all subsequent implicit references from that hart to the memory-management data structures. The SFENCE.VMA is used to flush any local hardware caches related to address translation. It is specified as a fence rather than a TLB flush to provide cleaner semantics with respect to which instructions are affected by the flush operation and to support a wider variety of dynamic caching structures and memory-management schemes. SFENCE.VMA is also used by higher privilege levels to synchronize page table writes and the address translation hardware.

**Implementation**

```text
Fence(Store, AddressTranslation)
```

## lb

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_lb)

**Encoding**

![Codificación de lb](images/lb.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11:0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x0` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x03` | opcode |

**Format**

```text
lb rd,offset(rs1)
```

**Description**

Loads a 8-bit value from memory and sign-extends this to XLEN bits before storing it in register rd.

**Implementation**

```text
x[rd] = sext(M[x[rs1] + sext(offset)][7:0])
```

## lh

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_lh)

**Encoding**

![Codificación de lh](images/lh.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11:0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x1` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x03` | opcode |

**Format**

```text
lh rd,offset(rs1)
```

**Description**

Loads a 16-bit value from memory and sign-extends this to XLEN bits before storing it in register rd.

**Implementation**

```text
x[rd] = sext(M[x[rs1] + sext(offset)][15:0])
```

## lw

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_lw)

**Encoding**

![Codificación de lw](images/lw.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11:0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x2` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x03` | opcode |

**Format**

```text
lw rd,offset(rs1)
```

**Description**

Loads a 32-bit value from memory and sign-extends this to XLEN bits before storing it in register rd.

**Implementation**

```text
x[rd] = sext(M[x[rs1] + sext(offset)][31:0])
```

## lbu

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_lbu)

**Encoding**

![Codificación de lbu](images/lbu.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11:0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x4` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x03` | opcode |

**Format**

```text
lbu rd,offset(rs1)
```

**Description**

Loads a 8-bit value from memory and zero-extends this to XLEN bits before storing it in register rd.

**Implementation**

```text
x[rd] = M[x[rs1] + sext(offset)][7:0]
```

## lhu

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_lhu)

**Encoding**

![Codificación de lhu](images/lhu.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11:0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x5` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x03` | opcode |

**Format**

```text
lhu rd,offset(rs1)
```

**Description**

Loads a 16-bit value from memory and zero-extends this to XLEN bits before storing it in register rd.

**Implementation**

```text
x[rd] = M[x[rs1] + sext(offset)][15:0]
```

## sb

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_sb)

**Encoding**

![Codificación de sb](images/sb.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `imm[11:5]` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x0` |  |
| 11:7 | `imm[4:0]` |  |
| 6:0 | `0x23` | opcode |

**Format**

```text
sb rs2,offset(rs1)
```

**Description**

Store 8-bit, values from the low bits of register rs2 to memory.

**Implementation**

```text
M[x[rs1] + sext(offset)] = x[rs2][7:0]
```

## sh

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_sh)

**Encoding**

![Codificación de sh](images/sh.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `imm[11:5]` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x1` |  |
| 11:7 | `imm[4:0]` |  |
| 6:0 | `0x23` | opcode |

**Format**

```text
sh rs2,offset(rs1)
```

**Description**

Store 16-bit, values from the low bits of register rs2 to memory.

**Implementation**

```text
M[x[rs1] + sext(offset)] = x[rs2][15:0]
```

## sw

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_sw)

**Encoding**

![Codificación de sw](images/sw.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `imm[11:5]` |  |
| 24:20 | `rs2` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x2` |  |
| 11:7 | `imm[4:0]` |  |
| 6:0 | `0x23` | opcode |

**Format**

```text
sw rs2,offset(rs1)
```

**Description**

Store 32-bit, values from the low bits of register rs2 to memory.

**Implementation**

```text
M[x[rs1] + sext(offset)] = x[rs2][31:0]
```

## jal

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_jal)

**Encoding**

![Codificación de jal](images/jal.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:12 | `imm[20|10:1|11|19:12]` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x6f` | opcode |

**Format**

```text
jal rd,offset
```

**Description**

Jump to address and place return address in rd.

**Implementation**

```text
x[rd] = pc+4; pc += sext(offset)
```

## jalr

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_jalr)

**Encoding**

![Codificación de jalr](images/jalr.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:20 | `imm[11:0]` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x0` |  |
| 11:7 | `rd` |  |
| 6:0 | `0x67` | opcode |

**Format**

```text
jalr rd,rs1,offset
```

**Description**

Jump to address and place return address in rd.

**Implementation**

```text
t =pc+4; pc=(x[rs1]+sext(offset))&∼1; x[rd]=t
```

## beq

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_beq)

**Encoding**

![Codificación de beq](images/beq.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `imm[12|10:5]` |  |
| 24:20 | `rs1` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x0` |  |
| 11:7 | `imm[4:1|11]` |  |
| 6:0 | `0x63` | opcode |

**Format**

```text
beq rs1,rs2,offset
```

**Description**

Take the branch if registers rs1 and rs2 are equal.

**Implementation**

```text
if (rs1 == rs2) pc += sext(offset)
```

## bne

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_bne)

**Encoding**

![Codificación de bne](images/bne.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `imm[12|10:5]` |  |
| 24:20 | `rs1` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x1` |  |
| 11:7 | `imm[4:1|11]` |  |
| 6:0 | `0x63` | opcode |

**Format**

```text
bne rs1,rs2,offset
```

**Description**

Take the branch if registers rs1 and rs2 are not equal.

**Implementation**

```text
if (rs1 != rs2) pc += sext(offset)
```

## blt

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_blt)

**Encoding**

![Codificación de blt](images/blt.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `imm[12|10:5]` |  |
| 24:20 | `rs1` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x4` |  |
| 11:7 | `imm[4:1|11]` |  |
| 6:0 | `0x63` | opcode |

**Format**

```text
blt rs1,rs2,offset
```

**Description**

Take the branch if registers rs1 is less than rs2, using signed comparison.

**Implementation**

```text
if (rs1 <s rs2) pc += sext(offset)
```

## bge

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_bge)

**Encoding**

![Codificación de bge](images/bge.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `imm[12|10:5]` |  |
| 24:20 | `rs1` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x5` |  |
| 11:7 | `imm[4:1|11]` |  |
| 6:0 | `0x63` | opcode |

**Format**

```text
bge rs1,rs2,offset
```

**Description**

Take the branch if registers rs1 is greater than rs2, using signed comparison.

**Implementation**

```text
if (rs1 >=s rs2) pc += sext(offset)
```

## bltu

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_bltu)

**Encoding**

![Codificación de bltu](images/bltu.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `imm[12|10:5]` |  |
| 24:20 | `rs1` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x6` |  |
| 11:7 | `imm[4:1|11]` |  |
| 6:0 | `0x63` | opcode |

**Format**

```text
bltu rs1,rs2,offset
```

**Description**

Take the branch if registers rs1 is less than rs2, using unsigned comparison.

**Implementation**

```text
if (rs1 >u rs2) pc += sext(offset)
```

## bgeu

[Ver en la fuente](https://msyksphinz-self.github.io/riscv-isadoc/#_bgeu)

**Encoding**

![Codificación de bgeu](images/bgeu.svg)

Tabla de campos derivada de la definición WaveDrom original (bits de mayor a menor peso).

| Bits | Campo o valor | Atributo original |
| --- | --- | --- |
| 31:25 | `imm[12|10:5]` |  |
| 24:20 | `rs1` |  |
| 19:15 | `rs1` |  |
| 14:12 | `0x7` |  |
| 11:7 | `imm[4:1|11]` |  |
| 6:0 | `0x63` | opcode |

**Format**

```text
bgeu rs1,rs2,offset
```

**Description**

Take the branch if registers rs1 is greater than rs2, using unsigned comparison.

**Implementation**

```text
if (rs1 >=u rs2) pc += sext(offset)
```
