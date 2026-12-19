# M1 - Bloques, herramientas y plataforma

Revisión R2, 2026-12-19. Estado: requisitos documentados; hito planificado. La implementación y sus resultados de aceptación se registran por historia.

[Índice](../../README.md) · [PRD](../../PRD.md) · [M0](../M0/README.md) · [M2](../M2/README.md)

**Ventana propuesta:** 24-30 diciembre de 2026.

## Objetivo de entrega

Preparar fuentes, programas y bloques básicos y comprobar la Nexys 4 DDR disponible.

## Alcance y condiciones de cierre

Construcción reproducible, pruebas unitarias de bloques, bytes de programas conocidos y prueba UART física. Todavía no se exige ejecutar el procesador completo.

El hito requiere sus criterios cumplidos, revisión del otro integrante y evidencia al nivel declarado. Las simulaciones, la implementación FPGA y las pruebas físicas se registran por separado. Los responsables de ejecución y revisión se asignan al planificar el hito.

## Épicas e historias

| Épica | Capacidad | Historias |
| --- | --- | --- |
| [EP-02](#ep-02) | Construcción y bloques básicos | [US-003](#us-003), [US-004](#us-004) |
| [EP-03](#ep-03) | Preparación de programas | [US-005](#us-005) |
| [EP-04](#ep-04) | Plataforma Nexys y comunicación | [US-006](#us-006) |

<a id="ep-02"></a>

## EP-02 - Construcción y bloques básicos

Disponer de un flujo reproducible y bloques con contratos comprobados.

<a id="us-003"></a>

### US-003 - Construir desde fuentes

Como integrante del equipo, quiero un flujo reproducible para trabajar en ambos entornos sin archivos personales.

**Dependencias de integración:** [US-001](../M0/README.md#us-001).

**ADRs relacionados:** [ADR-005](../../adr/ADR-005-herramientas.md), [ADR-006](../../adr/ADR-006-plataforma-clock.md).

**Trabajo previsto:**

- Fijar herramientas y estándar Verilog; lista de fuentes y configuración de IP.
- Automatizar pruebas y documentar creación del proyecto.

**Acceptance Criteria:**

<a id="us-003-ac1"></a>

- **AC1.** Una copia limpia construye y ejecuta las pruebas mínimas en ambos entornos declarados.

<a id="us-003-ac2"></a>

- **AC2.** Los comandos fallan con estado no exitoso si no se ejecutaron las pruebas pedidas.

<a id="us-003-ac3"></a>

- **AC3.** La lista de síntesis contiene fuentes Verilog e IP/constraints necesarios, sin módulos duplicados ni dependencia de rutas personales; los bancos auxiliares no se confunden con fuentes de síntesis.

**Comprobación prevista:** Construir desde una copia limpia en ambos entornos; ejecutar una prueba con resultado conocido y provocar un fallo para comprobar que el comando no informa éxito.

<a id="us-004"></a>

### US-004 - Disponer de bloques del procesador

Como integrante que verifica, quiero bloques con contratos probados para integrar las etapas con resultados conocidos.

**Dependencias de integración:** [US-002](../M0/README.md#us-002), [US-003](#us-003).

**ADRs relacionados:** [ADR-001](../../adr/ADR-001-memorias.md), [ADR-002](../../adr/ADR-002-ejecucion.md), [ADR-005](../../adr/ADR-005-herramientas.md).

**Trabajo previsto:**

- Implementar y verificar ALU/control/inmediatos/banco/memorias.
- Revisar anchos, signedness, shamt y latencias.

**Acceptance Criteria:**

<a id="us-004-ac1"></a>

- **AC1.** Los bancos unitarios comprueban ALU, decoder, inmediatos y banco de registros con casos básicos y de límite, incluidas escrituras a x0 y uso real de x31.

<a id="us-004-ac2"></a>

- **AC2.** La memoria cumple la latencia seleccionada y preserva bytes no escritos.

<a id="us-004-ac3"></a>

- **AC3.** Escrituras dirigidas a x0 no cambiarán su lectura; x1 a x31, incluido x31, serán utilizables por el programa.

<a id="us-004-ac4"></a>

- **AC4.** ALU y control cubren ADD/SUB, lógica, SLL/SRL/SRA, SLT/SLTU, signedness y shamt de cinco bits; NOR no se exige como instrucción del subconjunto.

<a id="us-004-ac5"></a>

- **AC5.** El generador de inmediatos y decoder se contrastan con las codificaciones R/I/S/B/U/J; se identifican combinaciones no admitidas y controles sin efectos.

<a id="us-004-ac6"></a>

- **AC6.** El banco tiene definido el conflicto WB/ID y lectura de depuración; cada puerto de memoria cumple el contrato de latencia y habilitación aceptado.

**Comprobación prevista:** Bancos autoverificables por bloque: encodings/immediatos conocidos, signo, shamt 0/31, x0/x31, conflicto WB/ID, latencia y escrituras por máscara.

<a id="ep-03"></a>

## EP-03 - Preparación de programas

Convertir assembly del subconjunto en bytes validados.

<a id="us-005"></a>

### US-005 - Convertir assembly a programa

Como operador, quiero traducir assembly y detectar errores para cargar bytes correctos del subconjunto.

**Dependencias de integración:** [US-001](../M0/README.md#us-001), [US-003](#us-003).

**ADRs relacionados:** [ADR-002](../../adr/ADR-002-ejecucion.md), [ADR-005](../../adr/ADR-005-herramientas.md).

**Trabajo previsto:**

- Integrar o implementar el traductor elegido y filtrar el subconjunto admitido.
- Acordar la convención HALT mediante ADR-002 y aplicarla consistentemente en el toolchain.

**Acceptance Criteria:**

<a id="us-005-ac1"></a>

- **AC1.** Etiquetas, inmediatos y HALT generan bytes conocidos.

<a id="us-005-ac2"></a>

- **AC2.** Entradas inválidas informan un error antes de transmitir una carga.

<a id="us-005-ac3"></a>

- **AC3.** Se documentará una palabra exacta de HALT; palabras cercanas no se aceptarán accidentalmente como esa instrucción.

<a id="us-005-ac4"></a>

- **AC4.** Programas con etiquetas, inmediatos y saltos producirán bytes conocidos en el orden declarado; HALT tendrá la codificación acordada.

<a id="us-005-ac5"></a>

- **AC5.** Una instrucción fuera del subconjunto, un registro o inmediato inválido producirán un diagnóstico antes de comenzar la carga.

**Comprobación prevista:** Pruebas de software con bytes esperados independientes: etiquetas adelante/atrás, HALT exacto, límites de inmediato y errores de registro/instrucción. Comprobar que un error impide iniciar la carga.

<a id="ep-04"></a>

## EP-04 - Plataforma Nexys y comunicación

Comprobar clock, reset y UART en la placa antes de integrar el procesador.

<a id="us-006"></a>

### US-006 - Validar la plataforma objetivo

Como integrante del equipo, quiero clock, reset y UART en Nexys para detectar problemas físicos antes de integrar el core.

**Dependencias de integración:** [US-002](../M0/README.md#us-002), [US-003](#us-003).

**ADRs relacionados:** [ADR-006](../../adr/ADR-006-plataforma-clock.md).

**Trabajo previsto:**

- Confirmar revisión/FPGA y XDC contra Digilent.
- Probar reset y comunicación con frecuencia/baudrate conocidos.

**Acceptance Criteria:**

<a id="us-006-ac1"></a>

- **AC1.** La prueba física documenta placa, bitstream, puerto y bytes recibidos/enviados.

<a id="us-006-ac2"></a>

- **AC2.** No se reutilizan pines de Basys y los comandos no intervienen la red de clock.

<a id="us-006-ac3"></a>

- **AC3.** Las entradas asíncronas y el reset tienen acondicionamiento documentado; el tick UART y los comandos no forman clocks del núcleo. La configuración de clock y baudrate es consistente.

**Comprobación prevista:** Checkpoint físico temprano: identificar placa/dispositivo y XDC, programar una prueba mínima y registrar puerto, frecuencia, reset y bytes en ambas direcciones.
