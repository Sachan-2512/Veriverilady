# ADR-005 - Reutilización, herramientas y aplicación

Estado: **propuesto**, 2026-12-18.

**Historias relacionadas:** [US-003](../requirement/M1/README.md#us-003), [US-004](../requirement/M1/README.md#us-004), [US-005](../requirement/M1/README.md#us-005), [US-016](../requirement/M5/README.md#us-016).

Restricciones confirmadas: Enzo usa Linux Zorin y Saqib Linux Mint; ambos trabajan con Vivado 2024.2. La interfaz final será TUI. TP1/TP2 funcionaron en esos entornos según el equipo; el TPF debe validarse nuevamente.

## Alternativas y propuesta

| Tema | Alternativas | Propuesta a revisar |
| --- | --- | --- |
| ALU | Adaptar la actual o implementar una nueva de 32 bits. | Evaluar adaptación con pruebas; añadir SLL/SLT/SLTU y shamt correcto. Reemplazar si el contrato queda menos claro que una ALU nueva. |
| UART | Reutilizar RX/TX/baud o reemplazarlos. | Reutilizar transporte con pruebas y adaptar errores/aceptación si hace falta; no reutilizar la FSM de calculadora como Debug Unit. |
| Traducción assembly | Toolchain externo con filtro o ensamblador limitado propio. | Comparar reproducibilidad y soporte del HALT antes de comprometer un ensamblador completo. Rechazar expansiones fuera del subconjunto. |
| Aplicación | Bibliotecas TUI sobre un cliente y modelo comunes; un cliente por comandos puede servir para pruebas tempranas. | Definir separación y contrato del cliente en M0. Elegir biblioteca y fijar dependencias antes de implementar US-016, sin acoplarlas al transporte. TUI en Zorin/Mint ya es el objetivo definido. |
| Simulación | Icarus/Verilator y xsim para IP, o Vivado para todo. | Simulación automatizada del RTL portable y xsim cuando se dependa de IP; registrar estándar y versiones compatibles. |

Mantener la historia y pruebas del TP2. El TPF tendrá una lista explícita de fuentes, evitando módulos duplicados y dependencias de carpetas generadas. RTL sintetizable en Verilog; el lenguaje de bancos y herramientas no impone un cambio al lenguaje de síntesis.

El software distinguirá traducción/validación, transporte, comandos/modelo de estado e interfaz. Una demo sin FPGA puede servir para desarrollar la UI, pero debe estar identificada y no sustituye evidencia del hardware.

## Consecuencias y cierre

La ALU actual es parametrizable, pero aumentar el ancho no implementa todas las operaciones de RISC-V ni su control. La UART tiene un contrato de TP2 que debe verificarse bajo cargas/snapshots. Las adaptaciones se justifican por comportamiento, no solo por conservar archivos.

**Cierre de diseño en M0:** elegir herramienta assembly y manejo exacto de HALT, estándar Verilog, simulador y flujo de IP compatible con Vivado 2024.2; fijar contratos de los bloques reutilizados y separación entre cliente, modelo y TUI. Definir el flujo y los comandos que deberán construir y probar el proyecto desde una copia limpia.

**Ejecución en M1:** [US-003](../requirement/M1/README.md#us-003) registra versiones efectivas de OS/dependencias e implementa y prueba los comandos de construcción; [US-004](../requirement/M1/README.md#us-004) y [US-005](../requirement/M1/README.md#us-005) comprueban bloques y traducción. No es necesario haber ejecutado estas comprobaciones para documentar su diseño.

**Detalle diferido a M5:** la biblioteca TUI y sus dependencias se eligen antes de implementar [US-016](../requirement/M5/README.md#us-016). Deben respetar el cliente y esquema de estado definidos en M0. El soporte de Zorin/Mint y la elección de TUI están definidos; otros OS y GUI quedan fuera del alcance inicial.
