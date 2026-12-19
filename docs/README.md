# Documentación del TPF

Procesador RISC-V de cinco etapas en Verilog, programable y depurable por UART sobre Nexys 4 DDR. Equipo: Enzo y Saqib.

Revisión R3, 2026-12-19. Estado: alcance y backlog documentados; M0 en curso por decisiones y contratos técnicos abiertos.

**Para retomar:** consultar el [estado de M0 y próximo trabajo](requirement/M0/README.md#retomar). La siguiente actividad es resolver los contratos de memoria de US-002; plataforma, entornos y TUI ya están definidos.

## Cómo recorrer la documentación

1. Leer el [PRD](PRD.md): visión, alcance, restricciones, calidad y calendario general.
2. Abrir el milestone correspondiente: allí están sus épicas, historias y criterios completos.
3. Consultar los [ADRs](adr/README.md) y la [arquitectura](requirement/architecture/README.md) enlazados cuando se necesite el detalle de una decisión o contrato.
4. Registrar implementación y evidencia en [changelogs](changelogs/README.md), enlazando los criterios originales.

<a id="milestones"></a>

## Milestones

| Hito | Épicas | Historias | Entrega |
| --- | --- | --- | --- |
| [M0](requirement/M0/README.md) | EP-01 | US-001 a US-002 | Definición del proyecto. |
| [M1](requirement/M1/README.md) | EP-02 a EP-04 | US-003 a US-006 | Bloques, herramientas y plataforma. |
| [M2](requirement/M2/README.md) | EP-05 | US-007 | Pipeline aritmético. |
| [M3](requirement/M3/README.md) | EP-06 | US-008 a US-009 | Memoria y dependencias. |
| [M4](requirement/M4/README.md) | EP-07 a EP-08 | US-010 a US-013 | Control y primera ejecución desde PC. |
| [M5](requirement/M5/README.md) | EP-09 a EP-11 | US-014 a US-017 | Sistema completo e integración final. |
| [M6](requirement/M6/README.md) | EP-12 | US-018 | Entrega y defensa. |

## Organización e identificadores

```text
docs/
  README.md
  PRD.md
  adr/
  bibliography/
  changelogs/Mx/EP-xx/US-xxx.md
  requirement/
    Mx/README.md
    architecture/
```

Los cuatro directorios principales son `adr`, `bibliography`, `changelogs` y `requirement`. El detalle técnico de arquitectura se consulta en [requirement/architecture](requirement/architecture/README.md).

La carpeta de cada milestone contiene un README con este orden: objetivo y cierre del hito, épicas, historias, Acceptance Criteria y comprobación prevista. Una épica pertenece a un milestone principal y cada historia tiene una sola ubicación de definición; las dependencias se enlazan a esa ubicación.

En esta línea base, las épicas y las historias se numeran consecutivamente al recorrer M0 → M6, y dentro de cada hito se sigue el orden de sus épicas. La numeración de US es global: continúa en la siguiente épica y no vuelve a empezar en cada carpeta. Los changelogs reproducen exactamente esa pertenencia y numeración.

| Elemento | Escritura | Alcance |
| --- | --- | --- |
| Milestone | `M0`, `M1`, ... | Resultado de entrega. |
| Épica | `EP-01`, `EP-02`, ... | Agrupación dentro de un hito. |
| User Story | `US-001`, `US-002`, ... | ID global, independiente del número de hito. |
| Criterio dentro de una historia | `AC1`, `AC2`, ... | Numeración local a esa US. |
| Criterio citado desde otro lugar | `US-011/AC1` | Referencia calificada y enlazada. |
| Decisión | `ADR-001`, ... | Registro de alternativa y consecuencias. |
| Calidad y restricciones generales | `RNF-001`, `RST-001`, ... | Condiciones transversales en el PRD. |

Ejemplo de referencia: [US-011/AC1](requirement/M4/README.md#us-011-ac1). Las anclas siguen `us-011` para la historia y `us-011-ac1` para el criterio. Desde otros documentos se usa el identificador calificado con su enlace, no un `AC1` aislado.

Una vez fijada esta línea base, los IDs se conservan para mantener la evidencia: mover una historia no cambia su ID ni los números de criterios ya referenciados. Las incorporaciones posteriores usan el siguiente ID disponible; no se renumera el trabajo existente para insertar una historia. Los criterios nuevos se agregan con un número disponible; no se reutiliza para un comportamiento distinto un número retirado. Si se mueve una historia, se actualizan todos sus enlaces. Las condiciones funcionales se definen junto a la US y los registros de implementación solo las referencian.

Los changelogs tienen un archivo por historia, preparado en su milestone y épica. Se completan cuando existe un incremento concreto del TPF y su evidencia, siguiendo el [criterio del registro](changelogs/README.md). Los que aún no tienen resultados permanecen vacíos; los planes y el estado de revisión se mantienen en los requerimientos.

## Entorno confirmado

Enzo usa Zorin y Saqib Mint; ambos trabajan con Vivado 2024.2 y disponen de la Nexys 4 DDR para checkpoints físicos. La interfaz del TPF será TUI. El funcionamiento previo de TP1/TP2 no reemplaza las pruebas de la implementación nueva.

## Fuentes

- [Consigna del trabajo final](bibliography/TRABAJO%20FINAL%202026.pdf), 20 páginas; las referencias usan la página del PDF desde 1. SHA-256: `5bde25c39a529f6fb2dde486652426c5d9024393db9f0697246961a75ca9a1c8`.
- [RV32I v2.1, biblioteca oficial edición v20260120](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html), para semántica de instrucciones.
- [Manual oficial Nexys 4 DDR rev. C](https://digilent.com/reference/_media/reference/programmable-logic/nexys-4-ddr/nexys4ddr_rm.pdf), revisión 2016-04-11.
- [Master XDC oficial](https://github.com/Digilent/digilent-xdc/blob/master/Nexys-4-DDR-Master.xdc), consultado el 2026-12-18; la adaptación registrará su revisión exacta y correspondencia física.
- [Referencia de instrucciones](bibliography/RISC-V_Instruction_Set_Specifications.md) disponible para consulta; no amplía el alcance del TPF.

Las propuestas del equipo se identifican como tales y se distinguen de las obligaciones de la consigna y la semántica de la ISA. Si cambia una fuente o una decisión, se revisan las historias y contratos afectados.
