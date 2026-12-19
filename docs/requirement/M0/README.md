# M0 - Definición del proyecto

Revisión R3, 2026-12-19. Estado: alcance cotejado; M0 en curso por decisiones y contratos de US-002 abiertos. La revisión de alcance se sigue en US-001.

[Índice](../../README.md) · [PRD](../../PRD.md) · [M1](../M1/README.md)

**Ventana propuesta:** 18-23 diciembre de 2026.

**Retomar desde:** [estado actual y próximo trabajo](#retomar). La siguiente actividad es concretar ADR-001 y el contrato de memoria; el recorrido completo de diseño está en US-002.

## Objetivo de entrega

Acordar qué se entrega, con qué restricciones y bajo qué contratos verificables. Al terminar M0, cada bloque debe tener una función, una interfaz y una forma de prueba definidas para comenzar la implementación incremental de M1.

La [consigna](../../bibliography/TRABAJO%20FINAL%202026.pdf) determina las obligaciones del TPF. La especificación de ISA precisa la semántica de las instrucciones incluidas. El libro y las implementaciones de consulta aportan alternativas de diseño; las alternativas elegidas se justifican en los ADRs. La lista de instrucciones del proyecto permanece limitada a las 32 de la página 14, más la convención de parada requerida.

## Alcance y condiciones de cierre

PRD y alcance revisados; decisiones bloqueantes resueltas; interfaces, protocolo y cartas de ciclos coherentes. M0 permanece en curso hasta cumplir [US-001](#us-001) y [US-002](#us-002).

El hito requiere sus criterios cumplidos, revisión del otro integrante y evidencia al nivel declarado. Las simulaciones, la implementación FPGA y las pruebas físicas se registran por separado. Los responsables de ejecución y revisión se asignan al planificar el hito.

## Épicas e historias

| Épica | Capacidad | Historias |
| --- | --- | --- |
| [EP-01](#ep-01) | Definición del producto y contratos | [US-001](#us-001), [US-002](#us-002) |

<a id="ep-01"></a>

## EP-01 - Definición del producto y contratos

Acordar el alcance y las fronteras antes de implementar el RTL afectado.

<a id="us-001"></a>

### US-001 - Acordar alcance verificable

Como integrante del equipo, quiero una línea base de requisitos para implementar y defender el alcance acordado.

**Dependencias de integración:** ninguna historia anterior.

**ADRs relacionados:** no requiere un ADR específico.

**Trabajo y estado:**

- Cotejo de obligaciones, páginas, historias y criterios: realizado el 2026-12-19; resultado en la [tabla de cobertura](#cotejo-consigna).
- Comprobación de las 32 instrucciones y exclusiones frente al PRD: realizada.
- Restricciones de plataforma y entorno: documentadas con la información confirmada por Enzo sobre ambos integrantes.
- Revisión conjunta del alcance por Enzo y Saqib: pendiente de registro.

**Acceptance Criteria:**

<a id="us-001-ac1"></a>

- **AC1.** Las obligaciones y propuestas del proyecto están expresadas en historias y criterios verificables, con referencias breves a la consigna o especificación cuando aporten contexto.

<a id="us-001-ac2"></a>

- **AC2.** Las instrucciones y exclusiones coinciden con el PRD; no hay aprobaciones supuestas.

<a id="us-001-ac3"></a>

- **AC3.** Las restricciones de plataforma, lenguajes y entorno están documentadas en el PRD y revisadas por Enzo y Saqib.

**Comprobación prevista:** Revisión cruzada del alcance contra la consigna (especialmente páginas 13-19) y las 32 filas de la matriz ISA. Registrar qué sigue propuesto y qué se acordó.

**Resultado documental:** AC1 y AC2 verificados en este cotejo. AC3 tiene la información documentada; falta registrar la revisión de ambos integrantes para completar el criterio y cerrar formalmente la historia. La evidencia está en el [changelog de US-001](../../changelogs/M0/EP-01/US-001.md).

<a id="cotejo-consigna"></a>

#### Cotejo de US-001 contra la consigna

Páginas del PDF contadas desde 1. «Cubierto» significa que existe un requisito y una comprobación planificados; su implementación y sus pruebas se realizarán en los hitos indicados.

| Página | Obligación | Dónde se exige y comprueba | Resultado del cotejo |
| --- | --- | --- | --- |
| 2, 4 | Procesador segmentado IF, ID, EX, MEM y WB, con Debug Unit por UART. | [US-007/AC3](../M2/README.md#us-007-ac3), [US-013/AC6](../M4/README.md#us-013-ac6). | Cubierto; la superposición de instrucciones se verifica en M2 y el recorrido UART en M4. |
| 5 (marco teórico) | Riesgos estructurales, de datos y de control presentados como contexto del pipeline. | [US-002/AC3](#us-002-ac3), [US-009/AC3](../M3/README.md#us-009-ac3), [US-010/AC2](../M4/README.md#us-010-ac2). | Se deriva su resolución para ejecutar correctamente; la organización de memorias y el arbitraje deben fijarse antes del RTL. |
| 13 | Programar y reprogramar mediante comandos UART. | [US-013/AC3](../M4/README.md#us-013-ac3), [US-014/AC3](../M5/README.md#us-014-ac3). | Cubierto; se exige carga y recarga reales. |
| 13 | Mantener el clock sin intervención del control de ejecución. | [RST-002](../../PRD.md#rst-002), [US-011/AC4](../M4/README.md#us-011-ac4), [US-011/AC6](../M4/README.md#us-011-ac6). | Cubierto; STEP habilita un ciclo del estado, con UART operativa durante pausa. |
| 13 | Documentar las decisiones y sus razones. | [RST-004](../../PRD.md#rst-004), [US-002/AC1](#us-002-ac1), [ADRs](../../adr/README.md). | Cubierto; las propuestas técnicas aún requieren resolución. |
| 13 | Interfaz de interacción y visualización GUI, TUI o CLI. | [US-016/AC5](../M5/README.md#us-016-ac5), [US-016/AC7](../M5/README.md#us-016-ac7). | Cubierto; el equipo eligió TUI. |
| 14 | Las 32 instrucciones enumeradas. | [Matriz ISA](../architecture/isa.md), [US-004](../M1/README.md#us-004), [US-008](../M3/README.md#us-008), [US-010](../M4/README.md#us-010), [US-018/AC3](../M6/README.md#us-018-ac3). | Coincidencia exacta de las 32 instrucciones; la regresión integral se exige en M6. |
| 15 | Enviar a PC los 32 registros, latches intermedios y memoria de datos usada. | [US-015/AC4](../M5/README.md#us-015-ac4), [US-015/AC6](../M5/README.md#us-015-ac6), [US-015/AC8](../M5/README.md#us-015-ac8). | Cubierto; el esquema y la definición de memoria usada deben cerrarse en US-002. |
| 16 | Escribir assembly, traducir a código máquina e incluir HALT/stop. | [US-005](../M1/README.md#us-005), [US-012/AC1](../M4/README.md#us-012-ac1). | Cubierto; la herramienta de traducción y la codificación de parada siguen propuestas. |
| 16 | Cargar y recargar dinámicamente sin resíntesis. | [US-013/AC4](../M4/README.md#us-013-ac4), [US-014/AC3](../M5/README.md#us-014-ac3). | Cubierto; la demostración conserva el mismo bitstream. |
| 16 | Responder qué ocurre con datos, registros, pipeline y memoria de programa al recargar. | [US-014/AC5](../M5/README.md#us-014-ac5), [US-014/AC6](../M5/README.md#us-014-ac6), [ADR-004](../../adr/ADR-004-reprogramacion.md). | Cubierto; la política debe concretarse en M0 y comprobarse en M5. |
| 17 | RUN hasta terminar; STEP de un ciclo; visualizar al finalizar RUN y tras cada STEP. | [US-011/AC3](../M4/README.md#us-011-ac3), [US-011/AC4](../M4/README.md#us-011-ac4), [US-016/AC4](../M5/README.md#us-016-ac4), [US-016/AC6](../M5/README.md#us-016-ac6). | Cubierto; STEP cuenta ciclos incluso con stall o drenaje, sin pasos ocultos. |
| 17 | Terminar con pipeline vacío y responder qué pasa sin instrucción de parada. | [US-012/AC4](../M4/README.md#us-012-ac4), [US-012/AC5](../M4/README.md#us-012-ac5), [US-012/AC6](../M4/README.md#us-012-ac6), [US-012/AC7](../M4/README.md#us-012-ac7). | Cubierto; se distinguen fin normal, caída fuera del programa y bucle recuperable. |
| 18 | Analizar camino crítico, skew y frecuencia; generar métricas Vivado y aplicar la configuración resultante. | [RNF-001](../../PRD.md#rnf-001), [US-017/AC3](../M5/README.md#us-017-ac3), [US-017/AC4](../M5/README.md#us-017-ac4). | Cubierto; la aceptación requiere reportes post-route y prueba del bitstream correspondiente. |
| 19 | Diseñar módulos, interacciones, pruebas e interpretación del estado antes del RTL. | [US-002/AC2](#us-002-ac2), [US-002/AC3](#us-002-ac3), [US-002/AC4](#us-002-ac4), [US-002/AC5](#us-002-ac5). | Cubierto en el [recorrido de diseño](#recorrido-us-002); todavía pendiente de completar. |

El conteo de la página 14 es: 10 operaciones R, 9 inmediatas aritméticas/lógicas, 5 loads, JALR, JAL, 3 stores, BEQ/BNE y LUI: **32 instrucciones**, más HALT/stop como convención adicional. No se incorporan instrucciones del libro fuera de esa lista por el solo hecho de aparecer en un datapath de referencia. La matriz ISA conserva las 32 filas y sus casos básicos de verificación.

#### Condiciones propias del proyecto

| Condición | Procedencia | Registro y verificación |
| --- | --- | --- |
| Hardware en Verilog sintetizable. | Alcance del proyecto definido por el equipo. | [RST-001](../../PRD.md#rst-001), [US-003](../M1/README.md#us-003). |
| Enzo y Saqib; Zorin y Mint; Vivado 2024.2; Nexys 4 DDR disponible; TUI. | Información y elección del equipo comunicadas por Enzo. La consigna admite distintos tipos de interfaz. | [PRD](../../PRD.md), [RST-003](../../PRD.md#rst-003), [RST-005](../../PRD.md#rst-005), [US-006](../M1/README.md#us-006), [US-016/AC7](../M5/README.md#us-016-ac7). |
| Defensa en la primera semana de febrero de 2027; día exacto pendiente. | Objetivo comunicado por el equipo. Las ventanas M0–M6 son una propuesta de planificación. | [Calendario](../../PRD.md); revisar al cerrar cada hito. |
| Timeouts, rechazo de cargas parciales y recuperación sin duplicar STEP. | Requisitos derivados para que carga y control sean recuperables; la consigna no fija el formato del protocolo. | [RNF-002](../../PRD.md#rnf-002), [US-013/AC5](../M4/README.md#us-013-ac5), [US-014/AC7](../M5/README.md#us-014-ac7), [US-014/AC9](../M5/README.md#us-014-ac9). |
| Snapshot coherente, control de validez y políticas para accesos/errores. | Requisitos derivados para interpretar y comprobar el estado requerido. Las políticas específicas siguen propuestas en los ADRs. | [US-015/AC10](../M5/README.md#us-015-ac10), [US-008/AC4](../M3/README.md#us-008-ac4), [US-012](../M4/README.md#us-012). |

**Conclusión del cotejo:** las obligaciones identificadas tienen una ubicación y una comprobación previstas. La definición de alcance está preparada para revisión del equipo. Las políticas de diseño abiertas quedan en US-002; no son obligaciones nuevas atribuidas a la consigna ni decisiones ya aceptadas.

<a id="us-002"></a>

### US-002 - Definir contratos de integración

Como integrante del equipo, quiero interfaces, latencias y estados explícitos para integrar núcleo, memorias y debug sin supuestos incompatibles.

**Dependencias de integración:** [US-001](#us-001).

**ADRs relacionados:** [ADR-001](../../adr/ADR-001-memorias.md), [ADR-002](../../adr/ADR-002-ejecucion.md), [ADR-003](../../adr/ADR-003-protocolo.md), [ADR-004](../../adr/ADR-004-reprogramacion.md), [ADR-005](../../adr/ADR-005-herramientas.md), [ADR-006](../../adr/ADR-006-plataforma-clock.md).

**Trabajo previsto:**

- Seguir el [recorrido de diseño](#recorrido-us-002), completando cada salida en el documento indicado.
- Recorrer cartas de ciclos y ejemplos de protocolo antes de aceptar los contratos y comenzar el RTL que depende de ellos.

**Acceptance Criteria:**

<a id="us-002-ac1"></a>

- **AC1.** Las alternativas bloqueantes están resueltas y su estado aceptado queda registrado.

<a id="us-002-ac2"></a>

- **AC2.** Una revisión de STEP, load-use, salto, HALT y recarga no descubre efectos sin contrato.

<a id="us-002-ac3"></a>

- **AC3.** El contrato de cada frontera identifica puertos, anchos, direcciones, latencias, habilitaciones y estado válido; los campos de los cuatro registros de pipeline tienen productor y consumidor identificados.

<a id="us-002-ac4"></a>

- **AC4.** El protocolo define comandos por estado, bytes de solicitudes/respuestas, tamaños, integridad, timeout, recuperación y ejemplos verificables, junto con el esquema de snapshot.

<a id="us-002-ac5"></a>

- **AC5.** Las cartas de ciclos cubren productor-consumidor, load-use, store dependiente, salto con HALT joven, pausa con WB/store pendientes y drenaje; no se dan por calculadas mientras las latencias sigan abiertas.

**Comprobación prevista:** Revisión de contratos y cartas de ciclos con PC/instrucción/valid y efectos MEM/WB. Recorrer los [escenarios del sistema](../architecture/sistema.md) y ejemplos binarios de cada comando y error.

<a id="recorrido-us-002"></a>

#### Recorrido para resolver US-002

Este es el orden de trabajo de diseño. Se parte del alcance cotejado en US-001 y de las propuestas existentes; cada paso produce un contrato concreto. El detalle técnico se conserva en arquitectura y ADRs, y su avance se enlaza desde el [changelog de US-002](../../changelogs/M0/EP-01/US-002.md).

| Paso | Trabajo | Entregable y ubicación | Cómo saber que está resuelto |
| --- | --- | --- | --- |
| 1 | Evaluar recursos de placa, clock/reset, reutilización de TP2, flujo de construcción y traducción de programas. | Decisiones y límites en [ADR-005](../../adr/ADR-005-herramientas.md) y [ADR-006](../../adr/ADR-006-plataforma-clock.md); diagrama de contexto en [sistema](../architecture/sistema.md). | Están identificados los componentes reutilizados/adaptados, herramientas, dominio de reloj, reset y responsabilidades de PC/FPGA. La frecuencia final queda para la medición, con una configuración inicial explícita para diseñar UART. |
| 2 | Elegir organización, capacidad y latencia de IMEM/DMEM y banco, acceso de debug, endian, tamaños y política de direcciones. | Decisión en [ADR-001](../../adr/ADR-001-memorias.md); mapa y contratos de memoria en [sistema](../architecture/sistema.md). | Un acceso de lectura/escritura tiene dirección, ancho, máscara, enable, instante de aceptación y de resultado definidos; se resuelven conflictos con carga/observación. |
| 3 | Dibujar el datapath de cinco etapas y detallar sus fronteras. | Diagrama de datapath, tabla de puertos y campos IF/ID, ID/EX, EX/MEM y MEM/WB en [sistema](../architecture/sistema.md); semántica en [ISA](../architecture/isa.md). | Cada campo tiene ancho, productor, consumidor, condición de avance/reset y valid. Se puede seguir una instrucción y sus efectos desde IF hasta WB. |
| 4 | Resolver forwarding/stall/flush y prioridad por antigüedad; definir RUN, STEP, pausa, HALT, drenaje y errores. | Decisión en [ADR-002](../../adr/ADR-002-ejecucion.md); tablas de estados, prioridades y habilitaciones en [sistema](../architecture/sistema.md). | Un STEP acepta exactamente un ciclo de ejecución; UART sigue activa. Cada combinación de riesgo, salto, parada y error determina qué avanza y qué puede escribir. |
| 5 | Resolver las cuatro preguntas de recarga y definir memoria usada. | Tabla por comando en [ADR-004](../../adr/ADR-004-reprogramacion.md): PC, registros, pipeline, IMEM, DMEM, validez y seguimiento de memoria usada. | Se distingue reset físico, reinicio de ejecución y nueva carga; se especifica qué se limpia, conserva o invalida, también ante una carga fallida o un programa más corto. |
| 6 | Especificar el protocolo y cómo la aplicación representa el estado. | [ADR-003](../../adr/ADR-003-protocolo.md): matriz de comandos por estado, solicitudes/respuestas byte a byte, snapshot y ejemplos; [ADR-005](../../adr/ADR-005-herramientas.md): traducción y recorrido TUI. | Los dos extremos pueden implementarse sin adivinar opcodes, orden de bytes, longitudes, integridad, timeouts, errores ni recuperación. Se calculan bytes y tiempos máximos de carga/volcado; se evita duplicar órdenes con efecto. |
| 7 | Calcular cartas de ciclos y recorrer casos de integración y error. | Cartas y resultados esperados en [sistema](../architecture/sistema.md); ejemplos de intercambio válidos/erróneos en [ADR-003](../../adr/ADR-003-protocolo.md). | Se completan los casos de AC5 y se contrastan con las latencias elegidas. Cada fila muestra ciclo habilitado, PC/instrucción/valid por etapa, stall/flush y escrituras MEM/WB. No quedan campos o efectos sin explicar. |
| 8 | Revisar consistencia entre diagramas, puertos, estados, protocolo y pruebas previstas. | ADRs con decisión, razón y estado registrados; enlaces de evidencia en el [changelog](../../changelogs/M0/EP-01/US-002.md). | Se verifican AC1–AC5 y se registra la revisión del equipo. Los contratos están listos para implementar M1 e integrar los hitos posteriores. |

Los pasos 1–2 permiten concretar 3–5; el esquema de estado y las políticas de 3–5 son entradas del protocolo del paso 6. Las cartas del paso 7 pueden obligar a corregir decisiones anteriores: se actualizan todos los contratos afectados antes de aceptarlos. La revisión del paso 8 cierra esa consistencia.

**Estado actual:** hay diagrama de contexto, matriz ISA y seis ADRs propuestos. El recorrido y las comprobaciones quedan planificados aquí; los contratos detallados, el datapath completo, los ejemplos binarios y las cartas calculadas siguen pendientes. Las pruebas RTL y físicas se ejecutan en M1–M6 según cada historia; M0 entrega su diseño y sus resultados esperados.

<a id="retomar"></a>

## Estado actual y próximo trabajo

El alcance, la jerarquía M0–M6, las 12 épicas, las 18 historias y sus criterios están documentados. También están definidos el subconjunto de 32 instrucciones más parada, Verilog, Nexys 4 DDR disponible, Zorin/Mint, Vivado 2024.2, TUI y el objetivo de defensa en la primera semana de febrero de 2027. Esos puntos no requieren una nueva elección de plataforma o interfaz.

| Elemento | Estado | Próxima acción |
| --- | --- | --- |
| [US-001/AC1](#us-001-ac1) y [US-001/AC2](#us-001-ac2) | Cotejo documental realizado. | Mantener la correspondencia con la consigna al precisar contratos. |
| [US-001/AC3](#us-001-ac3) | Restricciones documentadas; revisión conjunta sin registrar. | Completar la revisión del alcance; no supone volver a elegir los entornos ya definidos. |
| [US-002](#us-002) | Diseño conceptual y propuestas disponibles; contratos sin completar. | Resolver los acuerdos de la tabla siguiente y producir los entregables de AC1–AC5. |

### Acuerdos de diseño que siguen abiertos

Las propuestas siguientes ya están escritas; se debe elegir o ajustar su solución y concretar sus contratos. El estado «propuesto» refleja esas definiciones técnicas abiertas.

| Documento | Propuesta disponible | Qué falta acordar en M0 |
| --- | --- | --- |
| [ADR-001: memorias](../../adr/ADR-001-memorias.md) | IMEM/DMEM separadas, 256 palabras de 32 bits cada una, little-endian y evaluación inicial de LUTRAM combinacional. | Capacidad/mapa definitivos, tecnología, latencias por puerto, enables, máscaras, conflictos de acceso y comportamiento ante direcciones inválidas. |
| [ADR-002: ejecución](../../adr/ADR-002-ejecucion.md) | Saltos en EX, HALT exacto `0x0000000B`, ejecución por habilitaciones y terminación por drenaje. | Codificación de parada, estados/transiciones, cancelación, detección de errores y prioridades entre reset, pausa, stall, salto y HALT; efectos que sobreviven a cada caso. STEP de un ciclo y clock sin compuertas son requisitos definidos. |
| [ADR-004: recarga](../../adr/ADR-004-reprogramacion.md) | Validez y longitud de programa, entrada cero, limpieza de DMEM y rango de bytes leídos/escritos como memoria usada. | Qué limpia/conserva cada comando, unidades y límites de carga, confirmación final, recuperación de carga fallida y semántica exacta del volcado de memoria usada. |
| [ADR-003: protocolo](../../adr/ADR-003-protocolo.md) | UART inicial a 19200 baud, 8N1, protocolo binario con una solicitud en curso y respuestas explícitas. | Bytes de comandos/respuestas, framing y resincronización, algoritmo de integridad, tamaños, timeouts calculados, recuperación sin duplicar órdenes y esquema completo de snapshot. |
| [ADR-005: herramientas](../../adr/ADR-005-herramientas.md) | Evaluar reutilización de ALU/UART, traducción mediante herramienta externa o limitada propia y simulación automatizada. | Estándar Verilog, flujo de simulación/IP y construcción, herramienta de traducción con HALT exacto y límites de reutilización. La elección concreta de biblioteca TUI puede resolverse antes de US-016. |
| [ADR-006: integración inicial](../../adr/ADR-006-plataforma-clock.md) | Un dominio de sistema con habilitaciones; evaluar clock directo de placa o derivado mediante recursos dedicados. | Configuración inicial de clock/baudrate, reset y sincronización de entradas, junto con la estrategia de restricciones. La frecuencia final se obtiene de mediciones posteriores. |

### Primera actividad para continuar

Trabajar sobre **US-002, pasos 1–2**, comenzando por [ADR-001](../../adr/ADR-001-memorias.md) y coordinando la configuración inicial de [ADR-005](../../adr/ADR-005-herramientas.md) y [ADR-006](../../adr/ADR-006-plataforma-clock.md).

La salida concreta es una decisión justificada de memoria y una tabla en [sistema.md](../architecture/sistema.md) con capacidad/mapa, puertos, anchos, latencia de lectura/escritura, habilitaciones, máscaras y acceso de debug. Con esa base se completan datapath/campos de pipeline, riesgos y ejecución, recarga, protocolo/snapshot y cartas de ciclos, siguiendo los pasos 3–8. La documentación de alcance ya disponible es la entrada de este trabajo.

US-002 termina cuando se satisfacen [AC1](#us-002-ac1), [AC2](#us-002-ac2), [AC3](#us-002-ac3), [AC4](#us-002-ac4) y [AC5](#us-002-ac5). Las decisiones se registran en los ADRs y los contratos en arquitectura; los resultados comprobados se enlazan desde el changelog de la historia.

### Tareas posteriores que ya tienen ubicación

| Trabajo | Historia/hito donde se realiza |
| --- | --- |
| Registrar versiones efectivas de OS/dependencias y construir/probar desde una copia limpia. | [US-003](../M1/README.md#us-003), M1. |
| Verificar placa/dispositivo/XDC, reset y UART físicamente. | [US-006](../M1/README.md#us-006), M1. La disponibilidad de Nexys ya está confirmada. |
| Medir memorias/bloques y obtener reportes parciales de implementación del pipeline. | [US-004](../M1/README.md#us-004), M1, y [US-007](../M2/README.md#us-007), M2; se repite al integrar cambios. |
| Seleccionar biblioteca TUI, fijar sus dependencias y validar el recorrido en ambos Linux. | [US-016](../M5/README.md#us-016), M5, sobre el cliente/protocolo definido en M0. |
| Medir y aplicar frecuencia final, cerrar timing y repetir pruebas del sistema completo. | [US-017](../M5/README.md#us-017), M5. |
| Ajustar el ensayo al día exacto que confirme el profesor. | [US-018](../M6/README.md#us-018), M6; el objetivo sigue siendo la primera semana de febrero. |
