# RISC-V Instruction Set Specifications

Referencia local para consultar instrucciones y acompañar el estudio del procesador. El texto importado se conserva en inglés; las explicaciones propias en español se guardarán en documentos separados.

## Contenido disponible

| Documento | Contenido |
| --- | --- |
| [RV32I, RV64I Instructions](riscv-isadoc/rv32i-rv64i.md) | Las 51 instrucciones del capítulo 1, con sintaxis, descripción, pseudocódigo, diagramas SVG y tablas de campos de bits. |
| [Licencia original](riscv-isadoc/LICENSE) | Creative Commons Attribution 4.0 International (CC BY 4.0). |

Accesos para comenzar a estudiar:

- [Constantes y direcciones: `lui`](riscv-isadoc/rv32i-rv64i.md#lui) y [`auipc`](riscv-isadoc/rv32i-rv64i.md#auipc).
- [Operaciones con inmediatos: `addi`](riscv-isadoc/rv32i-rv64i.md#addi).
- [Operaciones entre registros: `add`](riscv-isadoc/rv32i-rv64i.md#add).
- [Acceso a memoria: `lb`](riscv-isadoc/rv32i-rv64i.md#lb), [`lw`](riscv-isadoc/rv32i-rv64i.md#lw) y [`sw`](riscv-isadoc/rv32i-rv64i.md#sw).
- [Saltos: `jal`](riscv-isadoc/rv32i-rv64i.md#jal) y [`jalr`](riscv-isadoc/rv32i-rv64i.md#jalr).
- [Bifurcaciones: `beq`](riscv-isadoc/rv32i-rv64i.md#beq) y [`bne`](riscv-isadoc/rv32i-rv64i.md#bne).

## Fuente y versión

- **Obra:** RISC-V ISA Specification / RISC-V Instruction Set Specifications.
- **Autor acreditado por el proyecto:** [msyksphinz](https://github.com/msyksphinz).
- **Sitio:** [RISC-V Instruction Set Specifications](https://msyksphinz-self.github.io/riscv-isadoc/#_rv32i_rv64i_instructions).
- **Repositorio:** [msyksphinz-self/riscv-isadoc](https://github.com/msyksphinz-self/riscv-isadoc).
- **Revisión importada:** [`916e8a35c48753d5655f3e20cbcaf4598f01fb6c`](https://github.com/msyksphinz-self/riscv-isadoc/tree/916e8a35c48753d5655f3e20cbcaf4598f01fb6c), del 2025-10-19 (UTC).
- **Fecha de importación:** 2026-12-17.
- **Base declarada por el README original:** RISC-V User-Level ISA v2.2.
- **Licencia del material importado:** [CC BY 4.0, texto original](riscv-isadoc/LICENSE).

Esta copia documenta una revisión fija y no se actualiza automáticamente. Es una referencia de terceros. Para resolver discrepancias o verificar requisitos normativos, consultar el [repositorio oficial de los manuales RISC-V](https://github.com/riscv/riscv-isa-manual) y seleccionar la versión correspondiente al proyecto.

## Alcance y adaptación

Se importó únicamente el capítulo 1, «RV32I, RV64I Instructions». El capítulo 2, «RV64I Instructions», y las demás extensiones del sitio quedan fuera de esta primera importación.

La agrupación y el título son los de la fuente: incluyen instrucciones de distintas extensiones y niveles de privilegio. No constituyen por sí solos una lista de instrucciones que deba implementar un procesador RV32I.

Cambios respecto del original:

- Conversión de las secciones de AsciiDoc/HTML a Markdown, con índice y enlaces locales.
- Conservación del texto, la sintaxis y el pseudocódigo originales, incluidas sus posibles erratas o simplificaciones.
- Copia sin modificaciones de los 51 SVG del capítulo, renombrados según la instrucción.
- Adición de tablas de bits derivadas de las definiciones WaveDrom de `source/rvi.adoc`, para poder consultar los campos también como texto.
- Adición de estas notas de procedencia y alcance en español.

Los diagramas están en `riscv-isadoc/images/` y usan rutas relativas: pueden consultarse sin conexión. No se necesita Mermaid ni generar nuevamente los diagramas para leer esta copia.

## Procedimiento de importación

Se descargó el archivo del repositorio fijado a la revisión indicada arriba. Se extrajo el capítulo 1 de `docs/index.html`, se cotejó con `source/rvi.adoc` y se copiaron sus imágenes desde `docs/images/`. El archivo `LICENSE` se conservó íntegro.

Para una futura actualización, repetir la selección del capítulo desde una nueva revisión, revisar los cambios de contenido y registrar aquí el nuevo identificador y la fecha. Las notas de estudio propias deben mantenerse aparte del material importado.
