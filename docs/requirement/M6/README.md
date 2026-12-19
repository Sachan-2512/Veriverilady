# M6 - Entrega y defensa

Revisión R2, 2026-12-19. Estado: requisitos documentados; hito planificado. La implementación y sus resultados de aceptación se registran por historia.

[Índice](../../README.md) · [PRD](../../PRD.md) · [M5](../M5/README.md)

**Ventana propuesta:** 28-31 enero de 2027.

## Objetivo de entrega

Llegar con informe, evidencia y demostración reproducible a la primera semana de febrero.

## Alcance y condiciones de cierre

Solo correcciones necesarias, regresión pertinente y ensayo por ambos integrantes; entrega lista al 31 de enero. Día de defensa a confirmar dentro del 1-7 de febrero de 2027.

El hito requiere sus criterios cumplidos, revisión del otro integrante y evidencia al nivel declarado. Las simulaciones, la implementación FPGA y las pruebas físicas se registran por separado. Los responsables de ejecución y revisión se asignan al planificar el hito.

## Épicas e historias

| Épica | Capacidad | Historias |
| --- | --- | --- |
| [EP-12](#ep-12) | Entrega y defensa | [US-018](#us-018) |

<a id="ep-12"></a>

## EP-12 - Entrega y defensa

Cerrar evidencia y una demostración repetible por ambos integrantes.

<a id="us-018"></a>

### US-018 - Defender una entrega reproducible

Como integrante del equipo, quiero evidencia y demo preparadas para defender cualquier parte del proyecto.

**Dependencias de integración:** [US-014](../M5/README.md#us-014), [US-016](../M5/README.md#us-016), [US-017](../M5/README.md#us-017).

**ADRs relacionados:** no requiere un ADR específico.

**Trabajo previsto:**

- Cerrar trazabilidad e informe con resultados identificados.
- Ensayar carga, STEP, riesgos, HALT y recarga con ambos integrantes.

**Acceptance Criteria:**

<a id="us-018-ac1"></a>

- **AC1.** Las obligaciones de la consigna tienen evidencia al nivel exigido y cada resultado identifica la historia y los criterios que comprueba.

<a id="us-018-ac2"></a>

- **AC2.** Enzo y Saqib pueden reproducir el recorrido y explicar decisiones y limitaciones.

<a id="us-018-ac3"></a>

- **AC3.** Cada una de las 32 filas de la matriz ISA tendrá un programa con codificación y resultado esperado comprobados independientemente.

<a id="us-018-ac4"></a>

- **AC4.** La batería cubrirá signo, límites de inmediatos, desplazamientos, enlace de saltos y acceso a memoria; no exigirá instrucciones fuera del subconjunto.

<a id="us-018-ac5"></a>

- **AC5.** Los programas y resultados tienen codificaciones/esperados independientes y un manifiesto de commit, configuración, herramientas, comandos y nivel de evidencia.

<a id="us-018-ac6"></a>

- **AC6.** La defensa incluye carga A, ejecución con riesgos, STEP observable, HALT, recarga B más corta y nueva ejecución sin cambiar el bitstream.

**Comprobación prevista:** Repetir la batería y demo final con manifiesto de fuentes/configuración; cada resultado enlaza sus criterios. Ensayar con Enzo y Saqib y comprobar el estado tras la demostración.
