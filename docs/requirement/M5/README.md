# M5 - Sistema completo e integración final

Revisión R2, 2026-12-19. Estado: requisitos documentados; hito planificado. La implementación y sus resultados de aceptación se registran por historia.

[Índice](../../README.md) · [PRD](../../PRD.md) · [M4](../M4/README.md) · [M6](../M6/README.md)

**Ventana propuesta:** 21-27 enero de 2027.

## Objetivo de entrega

Reprogramar, observar e interactuar por TUI con el sistema completo y una configuración física validada.

## Alcance y condiciones de cierre

Recarga y errores recuperables, snapshots completos, TUI comprobada en ambos Linux y cierre post-route con prueba física de la configuración final.

El hito requiere sus criterios cumplidos, revisión del otro integrante y evidencia al nivel declarado. Las simulaciones, la implementación FPGA y las pruebas físicas se registran por separado. Los responsables de ejecución y revisión se asignan al planificar el hito.

## Épicas e historias

| Épica | Capacidad | Historias |
| --- | --- | --- |
| [EP-09](#ep-09) | Reprogramación y recuperación | [US-014](#us-014) |
| [EP-10](#ep-10) | Estado observable y TUI | [US-015](#us-015), [US-016](#us-016) |
| [EP-11](#ep-11) | Cierre de implementación FPGA | [US-017](#us-017) |

<a id="ep-09"></a>

## EP-09 - Reprogramación y recuperación

Reemplazar programas y recuperar transferencias fallidas sin ejecutar imágenes parciales.

<a id="us-014"></a>

### US-014 - Reprogramar y recuperar cargas

Como operador, quiero reemplazar programas y recuperar transferencias fallidas para seguir trabajando con el mismo bitstream.

**Dependencias de integración:** [US-012](../M4/README.md#us-012), [US-013](../M4/README.md#us-013).

**ADRs relacionados:** [ADR-002](../../adr/ADR-002-ejecucion.md), [ADR-003](../../adr/ADR-003-protocolo.md), [ADR-004](../../adr/ADR-004-reprogramacion.md).

**Trabajo previsto:**

- Implementar política de limpieza/validez y recuperación.
- Probar programa más corto, corrupción, timeout y respuesta perdida.

**Acceptance Criteria:**

<a id="us-014-ac1"></a>

- **AC1.** A a B no deja residuos ejecutables ni escrituras tardías.

<a id="us-014-ac2"></a>

- **AC2.** La carga parcial nunca corre; la sesión se recupera conforme al protocolo sin duplicar STEP.

<a id="us-014-ac3"></a>

- **AC3.** Se ejecutará A y después B, más corto, sin resíntesis ni programación JTAG entre ambos.

<a id="us-014-ac4"></a>

- **AC4.** B no ejecutará la cola residual de A ni recibirá efectos tardíos de instrucciones de A en vuelo.

<a id="us-014-ac5"></a>

- **AC5.** La especificación responderá por separado qué se limpia, sobrescribe, invalida o conserva para cada comando.

<a id="us-014-ac6"></a>

- **AC6.** Una prueba con estado previo no nulo verificará todos esos elementos, incluido el conjunto de memoria usada.

<a id="us-014-ac7"></a>

- **AC7.** Corrupción detectable por la integridad elegida, longitud inválida y timeout de recepción dejarán el programa no ejecutable.

<a id="us-014-ac8"></a>

- **AC8.** Tras la recuperación documentada, otra carga válida será aceptada sin resíntesis y sin completar artificialmente los bytes perdidos.

<a id="us-014-ac9"></a>

- **AC9.** STEP y otras órdenes con efecto no se reintentarán automáticamente ante una respuesta perdida sin un mecanismo explícito contra duplicados.

<a id="us-014-ac10"></a>

- **AC10.** Se distinguirá reinicio de ejecución de reset físico, incluyendo validez de programa, memoria y comunicación.

**Comprobación prevista:** A largo seguido por B corto con estado previo no nulo; carga parcial, bytes corruptos detectables, longitudes erróneas, timeout y ACK perdido. Verificar recuperación sin doble STEP ni escritura tardía.

<a id="ep-10"></a>

## EP-10 - Estado observable y TUI

Interpretar un estado completo y coherente desde una interfaz de terminal.

<a id="us-015"></a>

### US-015 - Observar estado coherente

Como estudiante que depura, quiero leer registros, latches y memoria usada para explicar el estado de un ciclo.

**Dependencias de integración:** [US-002](../M0/README.md#us-002), [US-013](../M4/README.md#us-013).

**ADRs relacionados:** [ADR-001](../../adr/ADR-001-memorias.md), [ADR-003](../../adr/ADR-003-protocolo.md), [ADR-004](../../adr/ADR-004-reprogramacion.md).

**Trabajo previsto:**

- Implementar lectura/captura y esquema de snapshot versionado.
- Probar pipeline ocupado y casos de memoria usada.

**Acceptance Criteria:**

<a id="us-015-ac1"></a>

- **AC1.** Todos los campos declarados corresponden al mismo ciclo.

<a id="us-015-ac2"></a>

- **AC2.** Volcados truncados/versiones incompatibles se detectan y los tiempos quedan medidos.

<a id="us-015-ac3"></a>

- **AC3.** Los resultados se conservarán en 32 bits y la lectura de depuración devolverá el estado almacenado del ciclo observado.

<a id="us-015-ac4"></a>

- **AC4.** El volcado identificará x0 a x31 sin reservas ocultas y coincidirá con la lectura del estado detenido.

<a id="us-015-ac5"></a>

- **AC5.** La aplicación permitirá identificar cada registro y su valor completo de 32 bits.

<a id="us-015-ac6"></a>

- **AC6.** El esquema identificará cada campo, ancho, orden y bit valid, sin recortar campos por conveniencia de la visualización.

<a id="us-015-ac7"></a>

- **AC7.** Un snapshot con pipeline ocupado coincidirá campo a campo con los registros reales del ciclo detenido.

<a id="us-015-ac8"></a>

- **AC8.** La definición resolverá lecturas/escrituras, unidad de seguimiento, huecos y ausencia de accesos.

<a id="us-015-ac9"></a>

- **AC9.** Los casos sin accesos, accesos repetidos, bytes extremos y accesos descartados producirán el conjunto y los datos esperados.

<a id="us-015-ac10"></a>

- **AC10.** El núcleo permanecerá estable mientras se captura/lee el conjunto; no se mezclarán banco y latches de ciclos distintos.

<a id="us-015-ac11"></a>

- **AC11.** La aplicación verificará versión, tamaños y recepción completa; un volcado incompleto no reemplazará el último estado válido como si fuera actual.

<a id="us-015-ac12"></a>

- **AC12.** Se calcula y mide el tamaño/tiempo de un volcado máximo con el baudrate final; los timeout incluyen framing, integridad, respuestas y transporte.

**Comprobación prevista:** Capturar con pipeline ocupado, comparar campos reales y probar memoria sin accesos, accesos repetidos, dispersos y de borde. Rechazar schema incompatible/volcado truncado y medir el volcado máximo.

<a id="us-016"></a>

### US-016 - Operar desde una TUI

Como operador, quiero un flujo de carga y observación en terminal para usar el sistema sin bytes manuales.

**Dependencias de integración:** [US-005](../M1/README.md#us-005), [US-013](../M4/README.md#us-013), [US-015](#us-015).

**ADRs relacionados:** [ADR-003](../../adr/ADR-003-protocolo.md), [ADR-005](../../adr/ADR-005-herramientas.md).

**Trabajo previsto:**

- Integrar la TUI sobre transporte y modelo compartidos.
- Mostrar estado, causas y errores en Linux Zorin y Mint.

**Acceptance Criteria:**

<a id="us-016-ac1"></a>

- **AC1.** Carga, RUN, cada STEP y fin muestran el estado exigido.

<a id="us-016-ac2"></a>

- **AC2.** Desconexión y errores tienen diagnóstico y recuperación documentados.

<a id="us-016-ac3"></a>

- **AC3.** La aplicación informará la causa de terminación y mostrará el estado exigido al finalizar.

<a id="us-016-ac4"></a>

- **AC4.** STEP no ejecutará ciclos adicionales ocultos para completar una instrucción o el drenaje; la aplicación obtendrá y mostrará el estado tras cada paso.

<a id="us-016-ac5"></a>

- **AC5.** Un recorrido documentado realizará carga, STEP, RUN y consulta de registros, latches y memoria usada sin enviar bytes manualmente.

<a id="us-016-ac6"></a>

- **AC6.** La aplicación distinguirá estados, causas de parada y errores de comunicación; mostrará resultados tras cada STEP y al terminar RUN.

<a id="us-016-ac7"></a>

- **AC7.** La TUI permite seleccionar puerto y configuración admitida, identifica programa/estado/causa y presenta valores completos; se valida en Zorin y Mint.

<a id="us-016-ac8"></a>

- **AC8.** Se miden carga y STEP con actualización de pantalla; los timeout se derivan del tamaño máximo y se comprueba que la interfaz informa desconexiones y transferencias incompletas.

**Comprobación prevista:** En Zorin y Mint: seleccionar puerto, traducir, cargar, STEP, RUN, visualizar registros/latches/memoria y recuperar desconexión/error. Comprobar actualizaciones completas y sus tiempos en la placa.

<a id="ep-11"></a>

## EP-11 - Cierre de implementación FPGA

Medir y validar la configuración final de hardware.

<a id="us-017"></a>

### US-017 - Cerrar implementación FPGA

Como integrante del equipo, quiero reportes del diseño entregado para conocer sus límites y operar a una frecuencia válida.

**Dependencias de integración:** [US-006](../M1/README.md#us-006), [US-007](../M2/README.md#us-007), [US-014](#us-014), [US-015](#us-015). Los reportes parciales comienzan en M2; el cierre final incluye el hardware completo de carga/recarga y snapshot.

**ADRs relacionados:** [ADR-006](../../adr/ADR-006-plataforma-clock.md).

**Trabajo previsto:**

- Ejecutar síntesis e implementación desde M2 y repetir tras cambios relevantes.
- Cerrar timing/CDC/DRC y probar la configuración final.

**Acceptance Criteria:**

<a id="us-017-ac1"></a>

- **AC1.** Los reportes post-route cumplen el criterio temporal y restricciones del proyecto.

<a id="us-017-ac2"></a>

- **AC2.** Clock/baudrate y bitstream de la demostración pertenecen a la misma configuración.

<a id="us-017-ac3"></a>

- **AC3.** Los reportes post-route muestran ausencia de violaciones de setup, hold y ancho de pulso a la frecuencia entregada; se revisan caminos internos sin restricción, excepciones, CDC y DRC.

<a id="us-017-ac4"></a>

- **AC4.** Se registran camino crítico, retardo de datos, skew, incertidumbre, frecuencia aplicada y utilización; se repite la prueba UART y de programas con el bitstream correspondiente.

**Comprobación prevista:** Reportes de síntesis y post-route, clock/CDC/DRC y restricciones con excepciones justificadas. Repetir carga y programas UART a la frecuencia/baudrate del bitstream final.

## Presupuesto de comunicación

Para B bytes y UART 8N1 a b baud, el tiempo mínimo de línea es 10B/b segundos. A 19200 baud, 1024 bytes requieren al menos 0,533 s. Sumar framing, integridad, respuestas, ida/vuelta y renderizado para fijar metas y timeout. La frecuencia/baudrate finales deben corresponder a la configuración del bitstream.
