# M3 - Memoria y dependencias

Revisión R2, 2026-12-19. Estado: requisitos documentados; hito planificado. La implementación y sus resultados de aceptación se registran por historia.

[Índice](../../README.md) · [PRD](../../PRD.md) · [M2](../M2/README.md) · [M4](../M4/README.md)

**Ventana propuesta:** 7-13 enero de 2027.

## Objetivo de entrega

Ejecutar loads/stores y cadenas dependientes con datos correctos.

## Alcance y condiciones de cierre

Extensión, máscaras, direcciones y riesgos ALU/load a ALU/store comprobados sin NOP manuales. Las dependencias de saltos se completan en M4.

El hito requiere sus criterios cumplidos, revisión del otro integrante y evidencia al nivel declarado. Las simulaciones, la implementación FPGA y las pruebas físicas se registran por separado. Los responsables de ejecución y revisión se asignan al planificar el hito.

## Épicas e historias

| Épica | Capacidad | Historias |
| --- | --- | --- |
| [EP-06](#ep-06) | Memoria y dependencias de datos | [US-008](#us-008), [US-009](#us-009) |

<a id="ep-06"></a>

## EP-06 - Memoria y dependencias de datos

Ejecutar accesos de datos y dependencias sin NOP manuales.

<a id="us-008"></a>

### US-008 - Acceder a datos por tamaños

Como operador, quiero ejecutar loads y stores para usar datos de byte, media palabra y palabra.

**Dependencias de integración:** [US-007](../M2/README.md#us-007).

**ADRs relacionados:** [ADR-001](../../adr/ADR-001-memorias.md).

**Trabajo previsto:**

- Integrar selección/extensión y máscaras.
- Cubrir límites/alineación según el entorno de ejecución.

**Acceptance Criteria:**

<a id="us-008-ac1"></a>

- **AC1.** LB/LH y LBU/LHU se distinguen con bit de signo uno.

<a id="us-008-ac2"></a>

- **AC2.** SB/SH preservan vecinos y las direcciones inválidas no generan escrituras indebidas.

<a id="us-008-ac3"></a>

- **AC3.** LB/LH y LBU/LHU producirán extensiones distintas para datos cuyo bit de signo sea uno; SB/SH preservarán bytes vecinos.

<a id="us-008-ac4"></a>

- **AC4.** Las direcciones límite, negativas, fuera de rango y desalineadas seguirán una política explícita sin alias silencioso de direcciones inválidas.

**Comprobación prevista:** Simulación con bytes/medias palabras de signo uno, vecinos no nulos y direcciones negativas, desalineadas y de borde; contrastar memoria completa. Repetir programas representativos en placa al integrar UART.

<a id="us-009"></a>

### US-009 - Ejecutar dependencias sin NOP manual

Como operador, quiero usar resultados recién producidos para obtener el resultado correcto de programas dependientes.

**Dependencias de integración:** [US-008](#us-008).

**ADRs relacionados:** [ADR-001](../../adr/ADR-001-memorias.md), [ADR-002](../../adr/ADR-002-ejecucion.md).

**Trabajo previsto:**

- Integrar forwarding, bypass WB/ID y load-use según latencias.
- Revisar prioridades y dependencias de stores y saltos.

**Acceptance Criteria:**

<a id="us-009-ac1"></a>

- **AC1.** Los casos ALU/load a ALU/store producen los valores más recientes; las interacciones con saltos se completan en [US-010](../M4/README.md#us-010).

<a id="us-009-ac2"></a>

- **AC2.** Los stalls coinciden con el contrato y el modo pausado conserva el ciclo pendiente.

<a id="us-009-ac3"></a>

- **AC3.** La latencia de load-use y el arbitraje entre productores coincidirán con el contrato de memoria y riesgos aceptado.

<a id="us-009-ac4"></a>

- **AC4.** Se prueba forwarding a ambas fuentes, prioridad del productor más reciente, x0, base y dato de stores y bypass WB/ID; el resultado de un load no se confunde con su dirección.

**Comprobación prevista:** Casos dirigidos de forwarding desde ambas etapas, doble coincidencia, load-use, stores con base/dato dependientes, x0 y WB/ID; medir stalls conforme a la política aceptada.
