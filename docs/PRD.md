# PRD - Procesador RISC-V segmentado y depuración UART

Revisión R3, 2026-12-19. Estado: alcance, historias y criterios documentados; decisiones y contratos de M0 abiertos. El [estado de M0](requirement/M0/README.md#retomar) distingue los acuerdos de diseño de la ejecución de hitos posteriores. Defensa objetivo: primera semana de febrero de 2027; el día exacto lo confirma el profesor.

[Índice y convenciones](README.md) · [Milestones](README.md#milestones) · [ADRs](adr/README.md)

## Problema

El proyecto existente integra UART y una ALU de 8 bits para operar desde una PC. El TPF requiere ejecutar programas assembly en un procesador de cinco etapas y controlar y observar su estado desde la PC sin resintetizar al cambiar de programa.

La entrega integra hardware, software y evidencia: no alcanza con un datapath aislado ni con una interfaz que simule sus respuestas.

## Usuarios y responsabilidades

| Actor | Necesidad |
| --- | --- |
| Operador | Traducir y cargar un programa, ejecutarlo, reprogramar y conocer causas de parada/error. |
| Estudiante que depura | Avanzar un ciclo y observar registros, latches y memoria para explicar el pipeline. |
| Enzo y Saqib | Construir, verificar, integrar y defender el diseño y sus decisiones. |
| Profesor/evaluador | Repetir una demostración y contrastar resultados y decisiones con la consigna. |

## Recorrido principal

1. Escribir un programa assembly del subconjunto, con parada explícita.
2. Traducirlo y validar instrucciones, operandos, tamaño y entrada.
3. Cargarlo por UART y recibir confirmación de validez.
4. Ejecutar RUN o STEP; tras cada paso se presenta el estado requerido.
5. Al finalizar, comprobar pipeline vacío y visualizar resultados y causa.
6. Cargar un programa diferente con el mismo bitstream y repetir el recorrido.

La interfaz también debe permitir recuperar errores de comunicación y una ejecución sin parada de acuerdo con la política que se acepte.

## Alcance de la entrega

- Pipeline IF, ID, EX, MEM y WB para las [32 instrucciones](requirement/architecture/isa.md) de la consigna y una convención de HALT.
- Banco de 32 registros de 32 bits, PC, memorias y manejo correcto de dependencias y cambios de flujo.
- Debug Unit, carga y recarga por UART sin resíntesis.
- RUN, STEP de un ciclo, observación y finalización con pipeline vacío.
- Envío a PC de registros, contenido de los cuatro latches y memoria de datos usada.
- Traducción assembly a bytes cargables e interfaz TUI para Linux Zorin y Mint. La biblioteca y estructura de aplicación se definirán en ADR-005.
- Integración en Nexys 4 DDR, verificación, análisis temporal y documentación de decisiones y resultados.

## Exclusiones del alcance documentado

RV64, extensiones M/A/F/D/C, cachés, sistema operativo, ejecución privilegiada completa y memoria DDR externa no integran la primera entrega. Tampoco se comprometen ensamblador propio, RVFI, pruebas formales completas, historial gráfico ni periféricos adicionales. Estas exclusiones se revisarán si el profesor agrega condiciones.

Se trata de un subconjunto educativo de RV32I: no se declara conformidad completa con toda RV32I. La capacidad de memoria, codificación de parada y entorno de errores deben quedar expresos; no se heredan del nombre de la ISA.

## Restricciones y criterios de éxito

La aceptación funcional está definida junto a cada historia en los [milestones](README.md#milestones). Como resultado integral se espera:

- Todas las instrucciones del subconjunto verificadas y los programas de riesgos ejecutados con resultados conocidos.
- RUN y STEP con el mismo estado arquitectónico final; estado estable durante pausa y UART operativa.
- Demostración física de carga A, ejecución, recarga B más corta y nueva ejecución sin cambiar el bitstream.
- Snapshot completo y coherente con pipeline ocupado y al finalizar.
- Reportes post-route y prueba en placa de la configuración de frecuencia/baudrate entregada.
- Evidencia identificable y demostración reproducible por ambos integrantes.

El reloj no se habilita mediante compuertas o comandos: la ejecución se controla por enable. No se fija una frecuencia final hasta medir la implementación. Los presupuestos de interacción se establecerán con el tamaño de datos y formato UART; no se promete un tiempo arbitrario de volcado.

El entorno confirmado es Vivado 2024.2 sobre Linux Zorin (Enzo) y Linux Mint (Saqib), con Nexys 4 DDR disponible para checkpoints físicos. El funcionamiento previo de TP1/TP2 en esas plataformas no sustituye las pruebas del TPF. No se exige soporte Windows ni una GUI en la entrega inicial.

## Milestones y calendario

Fechas propuestas. Los enlaces llevan al documento completo del hito, con sus épicas, historias y criterios. Un prototipo contra un contrato no demuestra la integración física.

| Hito | Ventana | Resultado de entrega |
| --- | --- | --- |
| [M0](requirement/M0/README.md) | 18-23 dic 2026 | Alcance, decisiones bloqueantes, interfaces y pruebas definidos. |
| [M1](requirement/M1/README.md) | 24-30 dic 2026 | Construcción, bloques, traducción y prueba UART física. |
| [M2](requirement/M2/README.md) | 31 dic 2026-6 ene 2027 | Pipeline aritmético de cinco etapas y timing parcial. |
| [M3](requirement/M3/README.md) | 7-13 ene 2027 | Memoria y dependencias de datos. |
| [M4](requirement/M4/README.md) | 14-20 ene 2027 | Saltos, control y primer programa cargado desde PC ejecutado en placa. |
| [M5](requirement/M5/README.md) | 21-27 ene 2027 | Recarga, snapshots, TUI y cierre FPGA del sistema completo. |
| [M6](requirement/M6/README.md) | 28-31 ene 2027 | Evidencia, informe y ensayo de defensa. |

Objetivo: sistema completo al 27 de enero y entrega lista al 31. La primera semana de febrero se reserva para la defensa en el día que confirme el profesor. Desde M6 se priorizan correcciones necesarias y su regresión.

## Condiciones generales de calidad

Se aplican transversalmente. Los criterios funcionales y sus comprobaciones se leen en las historias; los siguientes IDs identifican condiciones generales del producto.

| ID | Condición | Cómo se comprueba |
| --- | --- | --- |
| <a id="rnf-001"></a>**RNF-001 - Cierre temporal** | La frecuencia entregada tendrá evidencia post-route de setup, hold, ancho de pulso y restricciones válidas. | Los reportes mostrarán ausencia de violaciones temporales a la frecuencia entregada y revisión de caminos internos sin restricciones. Se registrarán camino crítico, retardo de datos, skew, incertidumbre, recursos y frecuencia aplicada; no se confundirá skew con retardo combinacional. |
| <a id="rnf-002"></a>**RNF-002 - Comunicación recuperable** | Las esperas de comunicación tendrán límites y diagnósticos que permitan recuperar la sesión. | La especificación establecerá timeout de recepción en FPGA y de respuesta en PC con valores derivados del formato y baudrate. Desconexión, trama truncada y respuesta perdida producirán un diagnóstico y una secuencia de recuperación verificable. |
| <a id="rnf-003"></a>**RNF-003 - Construcción reproducible** | Un integrante podrá construir y verificar el diseño desde fuentes versionadas y una configuración de herramientas documentada. | Una copia limpia incluirá fuentes, dependencias/configuración de IP y restricciones necesarias, con versiones e instrucciones de construcción. El procedimiento no dependerá de rutas personales, proyectos generados sin fuentes o resultados viejos presentados como nuevos. |
| <a id="rnf-004"></a>**RNF-004 - Evidencia identificable** | Cada resultado de aceptación identificará versión del diseño, entorno, estímulo, esperado, obtenido y nivel de validación. | La evidencia distinguirá simulación, síntesis, implementación y prueba física; una prueba omitida no contará como aprobada. El material de defensa permitirá repetir los programas y vincular cada resultado con un requisito y prueba. |
| <a id="rnf-005"></a>**RNF-005 - Presupuesto de interacción** | Carga y volcado tendrán presupuestos de tiempo calculados y medidos para la configuración entregada. | Antes de aceptar el protocolo se calcularán bytes máximos, bits por trama UART y límites inferiores de carga y snapshot. En integración se medirán carga, STEP con visualización y volcado máximo; los timeout serán mayores que sus peores tiempos definidos y las metas quedarán registradas. |

## Restricciones del proyecto

| ID | Restricción | Comprobación |
| --- | --- | --- |
| <a id="rst-001"></a>**RST-001 - Lenguaje HDL** | El hardware entregado se desarrollará en Verilog sintetizable. | La lista de fuentes de síntesis identificará su estándar Verilog y compilará con el flujo elegido. Los bancos y herramientas auxiliares podrán usar otros lenguajes sin convertirse en fuentes sintetizables. |
| <a id="rst-002"></a>**RST-002 - Reloj no intervenido por ejecución** | RUN, STEP y pausa controlarán habilitaciones del estado, sin compuertas ni pulsos generados en la red de reloj del núcleo. | La revisión RTL y del netlist no encontrará clocks formados por comandos, tick de UART, botones o lógica combinacional. Una frecuencia derivada, si se utiliza, será generada y restringida con recursos dedicados; la frecuencia efectiva alimentará el cálculo del baudrate. |
| <a id="rst-003"></a>**RST-003 - Plataforma objetivo** | El sistema final será construido y demostrado en la Nexys 4 DDR disponible para el equipo. | Se identificarán revisión y dispositivo, y se contrastarán pines, clock y USB-UART con la documentación oficial de esa placa. La evidencia final incluirá una carga y ejecución físicas; no se usará un XDC de otra placa como sustituto. |
| <a id="rst-004"></a>**RST-004 - Diseño y decisiones documentados** | Se documentarán decisiones relevantes, módulos, interacciones y formas de prueba antes de implementar los contratos afectados. | Las decisiones bloqueantes tendrán alternativas, razones, consecuencias y estado; los diagramas serán consistentes con las interfaces. Los hitos, historias, decisiones y resultados estarán conectados mediante IDs estables; cambios de contratos actualizarán los documentos relacionados. |
| <a id="rst-005"></a>**RST-005 - Entornos de desarrollo soportados** | El flujo FPGA utilizará Vivado 2024.2 en Linux Zorin y Linux Mint; la TUI y sus dependencias deberán poder ejecutarse en ambos entornos. | La construcción desde fuentes documentará Vivado 2024.2, versiones efectivas de OS y dependencias auxiliares, y se reproducirá en los entornos de ambos integrantes. El recorrido de la TUI se probará en Zorin y Mint; la validación previa de TP1/TP2 no se presentará como validación del TPF. |

## Acuerdo de trabajo y evidencia

Cada historia tendrá una persona responsable de ejecución y la revisión del otro integrante. El reparto se acuerda al planificar el hito; ambos deben comprender y poder defender las interfaces y el recorrido completo.

Una historia está preparada cuando su alcance, contratos, decisiones bloqueantes y forma de prueba están definidos. Termina al cumplir sus AC, recibir revisión, superar la regresión pertinente y actualizar contratos y evidencia. Una decisión arquitectónica aceptada puede seguir pendiente de implementación.

Los testbenches serán autoverificables, con timeout y salida no exitosa ante discrepancia o ausencia de pruebas. Se utilizarán encodings y esperados independientes; las ondas ayudan al diagnóstico. Las pruebas de UART deben incluir bits reales por RX/TX, además de pruebas lógicas de comandos.

Cada resultado registrará historia/criterios cubiertos, fecha, commit y cambios locales relevantes, herramientas/versiones, programa/semilla, configuración y placa cuando corresponda, comando, esperado, obtenido y enlaces a logs/reportes. PASS exige ejecutar y superar las comprobaciones; FAIL indica discrepancia o fallo de herramienta; SKIP o pendiente no equivalen a PASS.

El [registro de avances](changelogs/README.md) enlaza esas evidencias sin redefinir los criterios. Tras cambiar fuentes, IP o constraints, se repite la verificación pertinente y se regenera la implementación que corresponda. Una simulación, un bitstream y una prueba física son resultados distintos.

Al revisar un hito se ajustan dependencias, esfuerzo y calendario. Ante retrasos se recortan mejoras opcionales, preservando las obligaciones de la consigna, carga dinámica, observabilidad, regresión básica y prueba física.

## Estado de M0

El [cotejo de alcance](requirement/M0/README.md#cotejo-consigna) relaciona las obligaciones con historias y criterios; las 32 instrucciones coinciden con la página 14. Los seis ADRs contienen propuestas de diseño. M0 permanece abierto hasta completar sus decisiones bloqueantes, interfaces, protocolo y cartas de ciclos, además de la revisión de alcance prevista en US-001.

El punto único para reanudar es [M0: estado actual y próximo trabajo](requirement/M0/README.md#retomar), con propuestas, acuerdos por resolver y entregables. El [recorrido de US-002](requirement/M0/README.md#recorrido-us-002) detalla cómo producirlos.

La plataforma Nexys 4 DDR, su disponibilidad, Verilog, Zorin/Mint, Vivado 2024.2 y TUI son condiciones definidas. Registrar versiones efectivas, comprobar el dispositivo/XDC y construir desde fuentes corresponde a M1; medir y aplicar la frecuencia final, a M5. La biblioteca TUI se selecciona antes de implementar US-016, conservando el contrato PC–FPGA definido en M0. Estas tareas no reabren las condiciones ya acordadas ni son resultados exigibles para cerrar el diseño de M0.
