# M2 - Pipeline aritmético

Revisión R2, 2026-12-19. Estado: requisitos documentados; hito planificado. La implementación y sus resultados de aceptación se registran por historia.

[Índice](../../README.md) · [PRD](../../PRD.md) · [M1](../M1/README.md) · [M3](../M3/README.md)

**Ventana propuesta:** 31 diciembre de 2026-6 enero de 2027.

## Objetivo de entrega

Ejecutar instrucciones aritméticas independientes en las cinco etapas con superposición real.

## Alcance y condiciones de cierre

Regresión incremental IF a WB, validez y pausa correctas, y primeros reportes de implementación parcial. Las dependencias cercanas se incorporan en M3.

El hito requiere sus criterios cumplidos, revisión del otro integrante y evidencia al nivel declarado. Las simulaciones, la implementación FPGA y las pruebas físicas se registran por separado. Los responsables de ejecución y revisión se asignan al planificar el hito.

## Épicas e historias

| Épica | Capacidad | Historias |
| --- | --- | --- |
| [EP-05](#ep-05) | Pipeline aritmético de cinco etapas | [US-007](#us-007) |

<a id="ep-05"></a>

## EP-05 - Pipeline aritmético de cinco etapas

Integrar IF a WB con superposición real y estado controlable.

<a id="us-007"></a>

### US-007 - Ejecutar pipeline aritmético

Como estudiante que depura, quiero ver instrucciones superpuestas para entender y validar las cinco etapas.

**Dependencias de integración:** [US-004](../M1/README.md#us-004).

**ADRs relacionados:** [ADR-001](../../adr/ADR-001-memorias.md), [ADR-002](../../adr/ADR-002-ejecucion.md).

**Trabajo previsto:**

- Integrar IF a WB incrementalmente y mantener regresión.
- Trazar identidad/valid y probar habilitación sin hazards cercanos.

**Acceptance Criteria:**

<a id="us-007-ac1"></a>

- **AC1.** Instrucciones independientes producen resultados correctos y superposición real.

<a id="us-007-ac2"></a>

- **AC2.** Una burbuja o pausa no provoca escritura de registro ni memoria.

<a id="us-007-ac3"></a>

- **AC3.** Una traza de instrucciones independientes mostrará superposición real y cuatro fronteras de segmentación.

<a id="us-007-ac4"></a>

- **AC4.** PC, instrucción y control conservarán su identidad al recorrer las etapas; una entrada inválida no producirá escrituras.

<a id="us-007-ac5"></a>

- **AC5.** El avance controlado y la pausa del core se verifican desde la integración aritmética aunque los comandos RUN/STEP por UART se completen en M4.

**Comprobación prevista:** Traza por ciclo de una secuencia independiente: comparar PC, instrucción, valid y controles en las cuatro fronteras; pausar con un resultado pendiente y conservar la regresión al agregar etapas.
