# Alcance de instrucciones

Revisión R0, 2026-12-18. Matriz derivada de la consigna, página 14. Todas las filas están pendientes de implementación y prueba del TPF.

[PRD](../../PRD.md) · [Bloques](../M1/README.md#us-004) · [Memoria](../M3/README.md#us-008) · [Saltos](../M4/README.md#us-010)

| Caso | Instrucción | Formato | Verificación básica planificada |
| --- | --- | --- | --- |
| ISA-01 | `add` | R | Suma y desborde modular. |
| ISA-02 | `sub` | R | Resta con resultado negativo. |
| ISA-03 | `sll` | R | Desplazamiento y máscara de shamt. |
| ISA-04 | `srl` | R | Desplazamiento lógico de valor negativo interpretado como bits. |
| ISA-05 | `sra` | R | Conservación de signo al desplazar. |
| ISA-06 | `and` | R | Máscaras complementarias. |
| ISA-07 | `or` | R | Unión de patrones. |
| ISA-08 | `xor` | R | Patrones iguales y distintos. |
| ISA-09 | `slt` | R | Comparación de operandos con distinto signo. |
| ISA-10 | `sltu` | R | Mismos bits que ISA-09 interpretados sin signo. |
| ISA-11 | `addi` | I | Inmediato negativo y límites de 12 bits. |
| ISA-12 | `andi` | I | Inmediato extendido y máscara. |
| ISA-13 | `ori` | I | Inmediato extendido y patrón. |
| ISA-14 | `xori` | I | Inmediato -1 e inversión. |
| ISA-15 | `slti` | I | Comparación con signo. |
| ISA-16 | `sltiu` | I | Inmediato extendido con signo y comparación sin signo. |
| ISA-17 | `slli` | I | shamt 0 y 31. |
| ISA-18 | `srli` | I | shamt 0 y 31. |
| ISA-19 | `srai` | I | shamt 0 y 31, operando negativo. |
| ISA-20 | `lb` | I | Byte con bit 7 en uno. |
| ISA-21 | `lh` | I | Media palabra con bit 15 en uno. |
| ISA-22 | `lw` | I | Palabra conocida y dirección límite válida. |
| ISA-23 | `lbu` | I | Mismo byte que ISA-20, sin signo. |
| ISA-24 | `lhu` | I | Misma media palabra que ISA-21, sin signo. |
| ISA-25 | `jalr` | I | Enlace, dependencia de rs1 y limpieza de bit 0. |
| ISA-26 | `sb` | S | Un byte y preservación de vecinos. |
| ISA-27 | `sh` | S | Media palabra y preservación de vecinos. |
| ISA-28 | `sw` | S | Palabra completa. |
| ISA-29 | `beq` | B | Tomado/no tomado, adelante y atrás. |
| ISA-30 | `bne` | B | Tomado/no tomado, adelante y atrás. |
| ISA-31 | `lui` | U | Campo superior y ceros inferiores. |
| ISA-32 | `jal` | J | Destino relativo al PC y enlace PC+4. |

Cada fila identifica un caso de instrucción. El programa concreto deberá conservar bytes y esperados independientes antes de declarar PASS. Las historias de memoria, dependencias y saltos completan los casos combinados y límites; la batería completa se comprueba en [US-018/AC3](../M6/README.md#us-018-ac3).

## Fuentes semánticas

La referencia normativa del subconjunto es [RV32I v2.1, edición oficial v20260120](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html). Se debe consultar al implementar cada fila; los ejemplos gráficos de la consigna no sustituyen sus codificaciones. En particular, JAL usa PC e inmediato para el destino; `rd` recibe el enlace, no proporciona el destino.

No se incluyen AUIPC, las demás ramas, FENCE, CSR ni RV64 por estar fuera de la lista de la consigna. La convención HALT y las codificaciones no admitidas se resolverán en [ADR-002](../../adr/ADR-002-ejecucion.md); su agregado no convierte la entrega en RV32I completa.
