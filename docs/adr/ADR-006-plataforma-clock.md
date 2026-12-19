# ADR-006 - Plataforma, clock/reset y timing

Estado: **propuesto**, 2026-12-18.

**Historias relacionadas:** [US-003](../requirement/M1/README.md#us-003), [US-017](../requirement/M5/README.md#us-017), [US-006](../requirement/M1/README.md#us-006).

## Contexto y fuentes

La plataforma objetivo acordada es Nexys 4 DDR. El [manual oficial rev. C](https://digilent.com/reference/_media/reference/programmable-logic/nexys-4-ddr/nexys4ddr_rm.pdf) identifica el dispositivo XC7A100T-1CSG324C; el [Master XDC oficial](https://github.com/Digilent/digilent-xdc/blob/master/Nexys-4-DDR-Master.xdc) declara clock de 100 MHz en E3. Debe confirmarse que corresponden a la placa física del equipo antes de generar el proyecto final.

El equipo confirmó disponibilidad física de la Nexys y uso de Vivado 2024.2 en Zorin y Mint. Esa disponibilidad permite planificar checkpoints físicos desde M1; no constituye todavía una medición del nuevo diseño.

## Alternativas y propuesta

Usar clock directo de placa o derivar una frecuencia con recursos dedicados son alternativas de integración; ninguna habilita generar pulsos de clock desde UART, botones o un contador en lógica. Se propone un único dominio de sistema y clock enables para ejecución. El tick UART es habilitación, no reloj del core.

El objetivo inicial a evaluar puede ser el clock de placa. La frecuencia final se decide con reportes de implementación y pruebas; no se heredan 50 MHz del TP2 ni cifras de otros diseños. Si se usa MMCM/Clocking Wizard, registrar configuración, restricciones de clocks generados, reset/locked y cálculo actualizado de baudrate.

Sincronizar entradas asíncronas y definir el acondicionamiento de reset. Un botón físico no debe convertirse en clock; si se agrega STEP local, requiere sincronización, antirrebote y una prioridad explícita frente a UART. STEP local es opcional, no condición para cumplir el modo UART.

## Cierre de diseño en M0

Fijar una configuración inicial de clock y baudrate, el uso de recursos dedicados si corresponde, la distribución de habilitaciones, la política de reset/sincronización y la estrategia de restricciones. La elección de Nexys 4 DDR y su disponibilidad están definidas; la aceptación del diseño inicial no exige haber medido la frecuencia final del procesador.

## Comprobaciones de implementación

- Registrar revisión, dispositivo y conexión USB-UART/JTAG de la placa disponible; documentar las dependencias del flujo sobre Vivado 2024.2 en ambos entornos.
- Adaptar solo los puertos utilizados del XDC oficial, registrar su revisión exacta y revisar direcciones de RX/TX desde la FPGA. No copiar restricciones de Basys 3.
- Revisar clock, reset, CDC y caminos sin restricciones; toda excepción temporal debe justificarse y no ocultar caminos internos funcionales.
- Registrar setup/hold/pulse width post-route, camino crítico, retardo de datos, skew, incertidumbre y recursos. Reducir frecuencia no corrige automáticamente hold o CDC.
- Repetir pruebas UART y del programa a la configuración final. El bitstream y la evidencia deben corresponder al mismo conjunto de fuentes/IP/constraints.

La identificación y prueba mínima de plataforma se realizan en [US-006](../requirement/M1/README.md#us-006), M1; el cierre temporal final ocurre en [US-017](../requirement/M5/README.md#us-017), M5, con mediciones parciales desde [US-007](../requirement/M2/README.md#us-007), M2. No se declara aceptada una frecuencia máxima por una simulación funcional o por generar un bitstream.
