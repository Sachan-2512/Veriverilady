# M4 - Control y primera ejecución desde PC

Revisión R2, 2026-12-19. Estado: requisitos documentados; hito planificado. La implementación y sus resultados de aceptación se registran por historia.

[Índice](../../README.md) · [PRD](../../PRD.md) · [M3](../M3/README.md) · [M5](../M5/README.md)

**Ventana propuesta:** 14-20 enero de 2027.

## Objetivo de entrega

Cargar un programa por UART y ejecutarlo con saltos, RUN/STEP y parada definidos.

## Alcance y condiciones de cierre

Saltos y HALT correctos, drenaje y recuperación definidos y primer recorrido de carga/ejecución en placa. La TUI y el volcado completo se cierran en M5.

El hito requiere sus criterios cumplidos, revisión del otro integrante y evidencia al nivel declarado. Las simulaciones, la implementación FPGA y las pruebas físicas se registran por separado. Los responsables de ejecución y revisión se asignan al planificar el hito.

## Épicas e historias

| Épica | Capacidad | Historias |
| --- | --- | --- |
| [EP-07](#ep-07) | Control de flujo y ejecución | [US-010](#us-010), [US-011](#us-011), [US-012](#us-012) |
| [EP-08](#ep-08) | Carga y ejecución por UART | [US-013](#us-013) |

<a id="ep-07"></a>

## EP-07 - Control de flujo y ejecución

Resolver saltos, habilitación, parada y recuperación con prioridades explícitas.

<a id="us-010"></a>

### US-010 - Cambiar el flujo del programa

Como operador, quiero usar ramas y llamadas para ejecutar bucles y secuencias no lineales.

**Dependencias de integración:** [US-009](../M3/README.md#us-009).

**ADRs relacionados:** [ADR-002](../../adr/ADR-002-ejecucion.md).

**Trabajo previsto:**

- Integrar BEQ/BNE/JAL/JALR y prioridades de redirección.
- Probar descartes de instrucciones con efectos y de HALT.

**Acceptance Criteria:**

<a id="us-010-ac1"></a>

- **AC1.** Destino y PC+4 de enlace coinciden con la ISA, incluidos operandos de branch/JALR dependientes de ALU/load.

<a id="us-010-ac2"></a>

- **AC2.** Ninguna instrucción descartada escribe ni detiene el programa.

<a id="us-010-ac3"></a>

- **AC3.** Se comprobarán ambas fuentes, productores consecutivos del mismo destino, x0 y dependencias de datos/base de store y operandos de salto.

<a id="us-010-ac4"></a>

- **AC4.** Un store y una escritura de registro situados después de un salto tomado no tendrán efecto.

<a id="us-010-ac5"></a>

- **AC5.** HALT y errores encontrados exclusivamente en el camino descartado no detendrán el programa.

<a id="us-010-ac6"></a>

- **AC6.** BEQ/BNE se prueban tomados y no tomados hacia adelante y atrás; JAL/JALR se prueban con enlace, destino y alineación según el entorno definido.

**Comprobación prevista:** Programas de bucles y saltos con operandos dependientes; branch tomado/no tomado y salto sobre store, escritura, HALT e ilegal. Comprobar destino, enlace y ausencia de efectos descartados.

<a id="us-011"></a>

### US-011 - Controlar RUN y STEP

Como estudiante que depura, quiero ejecutar continuamente o un ciclo para comparar el estado del mismo programa.

**Dependencias de integración:** [US-007](../M2/README.md#us-007).

**ADRs relacionados:** [ADR-002](../../adr/ADR-002-ejecucion.md), [ADR-003](../../adr/ADR-003-protocolo.md).

**Trabajo previsto:**

- Implementar habilitación, pausa y reinicio; ensayar con riesgos una vez integrados.
- Probar UART activa durante pausa.

**Acceptance Criteria:**

<a id="us-011-ac1"></a>

- **AC1.** Un STEP aceptado genera exactamente un avance lógico incluso con stall.

<a id="us-011-ac2"></a>

- **AC2.** RUN y STEP repetidos producen el mismo estado final; pausa/reset respetan efectos pendientes.

<a id="us-011-ac3"></a>

- **AC3.** RUN con programa válido iniciará o continuará la ejecución sin requerir un comando por ciclo.

<a id="us-011-ac4"></a>

- **AC4.** El contador de ciclos habilitados aumentará en uno por STEP aceptado, incluido un ciclo con stall o drenaje pendiente.

<a id="us-011-ac5"></a>

- **AC5.** PC, registros de pipeline, banco, escrituras de DMEM y contadores de ejecución no cambiarán durante la pausa, salvo reset o carga aceptados.

<a id="us-011-ac6"></a>

- **AC6.** Se pausará con WB y store pendientes y se comprobará que los ciclos físicos de UART no adelantan sus efectos.

<a id="us-011-ac7"></a>

- **AC7.** El reinicio de ejecución limpiará PC/pipeline/banco según su contrato incluso si el core está pausado; se probará con store y WB pendientes.

**Comprobación prevista:** Contar ciclos habilitados por STEP, pausar durante stall y con WB/store pendientes, reiniciar y comparar estado final RUN contra STEP. Probar la UART mientras el core está detenido.

<a id="us-012"></a>

### US-012 - Terminar y recuperar ejecución

Como operador, quiero distinguir HALT, pausa y error para confiar en el estado final y recuperar programas sin parada.

**Dependencias de integración:** [US-010](#us-010), [US-011](#us-011).

**ADRs relacionados:** [ADR-002](../../adr/ADR-002-ejecucion.md), [ADR-004](../../adr/ADR-004-reprogramacion.md).

**Trabajo previsto:**

- Integrar parada, drenaje y motivos observables.
- Probar falta de HALT y cancelación de un bucle.

**Acceptance Criteria:**

<a id="us-012-ac1"></a>

- **AC1.** HALT respeta antigüedad y fin normal exige pipeline vacío.

<a id="us-012-ac2"></a>

- **AC2.** Un bucle se puede recuperar; errores del camino descartado no paran.

<a id="us-012-ac3"></a>

- **AC3.** La parada válida conservará efectos anteriores y excluirá efectos de instrucciones posteriores.

<a id="us-012-ac4"></a>

- **AC4.** El evento de fin normal exigirá valid=0 en IF/ID, ID/EX, EX/MEM y MEM/WB y ninguna escritura pendiente.

<a id="us-012-ac5"></a>

- **AC5.** El último store y WB anteriores a HALT completarán antes del evento; una pausa intermedia no se presentará como finalización.

<a id="us-012-ac6"></a>

- **AC6.** Un programa sin HALT que alcance el límite de carga informará la condición definida, sin ejecutar residuos de otra carga.

<a id="us-012-ac7"></a>

- **AC7.** Un bucle seguirá siendo controlable desde la PC: la secuencia de pausa/cancelación definida permitirá recuperar el sistema.

**Comprobación prevista:** Programas con HALT y efectos anteriores/posteriores, HALT descartado por salto, caída fuera de longitud y bucle. Verificar causas, pipeline vacío al terminar y recuperación desde PC.

<a id="ep-08"></a>

## EP-08 - Carga y ejecución por UART

Conectar traducción, carga y ejecución reales con el mismo bitstream.

<a id="us-013"></a>

### US-013 - Cargar y ejecutar desde UART

Como operador, quiero cargar un programa desde la PC para ejecutarlo sin resintetizar.

**Dependencias de integración:** [US-002](../M0/README.md#us-002), [US-005](../M1/README.md#us-005), [US-011](#us-011), [US-006](../M1/README.md#us-006).

**ADRs relacionados:** [ADR-003](../../adr/ADR-003-protocolo.md), [ADR-004](../../adr/ADR-004-reprogramacion.md).

**Trabajo previsto:**

- Implementar transporte/controlador/loader según protocolo.
- Verificar RX/TX reales y probar primer recorrido en Nexys.

**Acceptance Criteria:**

<a id="us-013-ac1"></a>

- **AC1.** La FPGA recibe el programa y solo permite RUN tras carga válida.

<a id="us-013-ac2"></a>

- **AC2.** Un comando no válido para el estado no altera el núcleo.

<a id="us-013-ac3"></a>

- **AC3.** La secuencia de carga dejará instrucciones verificables en IMEM y solo habilitará ejecución cuando la carga se complete.

<a id="us-013-ac4"></a>

- **AC4.** Se conservará el mismo bitstream durante carga y ejecución; tamaños y direcciones inválidos se rechazarán sin ejecutar datos parciales.

<a id="us-013-ac5"></a>

- **AC5.** La matriz de comandos resolverá órdenes durante ejecución, carga, respuesta ocupada y estados terminales; una orden rechazada no modificará el núcleo.

<a id="us-013-ac6"></a>

- **AC6.** La prueba de integración transmite bits por el RX del diseño y decodifica su TX, incluyendo bytes consecutivos y TX ocupado; el contenido cargado se contrasta con el programa enviado.

**Comprobación prevista:** Simulación serie con RX/TX reales y primer recorrido en Nexys: traducir, cargar, verificar validez y ejecutar. Probar comando desconocido/estado inválido y TX ocupado.
