# Arquitectura de contexto y contratos de M0

Revisión R0, 2026-12-18. Especificación conceptual propuesta; los nombres indican responsabilidades, no módulos Verilog ya implementados.

[PRD](../../PRD.md) · [ADRs](../../adr/README.md) · [US-002](../M0/README.md#us-002)

El [estado actual de M0](../M0/README.md#retomar) concentra los acuerdos abiertos y el próximo trabajo. Este documento describe el sistema; los contratos detallados se incorporan al resolver US-002.

```mermaid
flowchart LR
    A["Assembly"] --> PC["Aplicación PC: traducción y control"]
    PC <-->|"UART"| U["RX / TX / transporte"]
    U <-->|"Bytes y aceptación"| D["Debug Unit: comandos, carga y observación"]
    D -->|"Escritura de programa"| IM["IMEM"]
    D <-->|"Control y snapshot"| C["Core IF / ID / EX / MEM / WB"]
    IM -->|"Instrucción"| C
    C <-->|"Acceso de datos"| DM["DMEM"]
    DM -->|"Lectura de depuración"| D
```

El diagrama separa responsabilidades lógicas. Ubicar las memorias dentro o fuera del módulo de integración del core se decidirá al fijar puertos. No implica clocks distintos.

## Fronteras

| Frontera | Contrato requerido antes del RTL dependiente | Estado |
| --- | --- | --- |
| PC a transporte | UART, trama, longitud, integridad, timeout y respuesta. | ADR-003 propuesto; formato byte a byte pendiente. |
| Debug a core | Reset, habilitación, stop-fetch/cancelación, estado, causa y lectura de registros/latches. | ADR-002 propuesto; tabla de estados a cerrar. |
| Debug a IMEM | Direcciones, ancho, aceptación de escritura, validez y final de carga. | ADR-001/004 propuestos. |
| Core a memorias | Tamaños, mapa, endian, latencia, enables y máscara. | ADR-001 propuesto. |
| Entre etapas | Campos, anchos, etapa productora/consumidora, valid y prioridades. | Se fijarán tras ADR-001/002. |
| FPGA a placa | Dispositivo, pines, clock, reset, UART e IP. | Nexys y Vivado 2024.2 definidos; clock/reset inicial por concretar en ADR-006. Identificación física y XDC se comprueban en US-006, M1. |

## Estado y efectos

La propuesta exige identificar como mínimo PC, cuatro valid, banco, controles de escritura, metadatos de memoria usada y estado/causa de ejecución. Cada efecto de WB/store debe estar condicionado por validez y avance del core. El reloj físico continúa durante pausa y transferencia UART.

La solución elegida debe resolver reset frente a pausa, flush frente a stall, productores de forwarding, HALT especulativo, errores de instrucciones más antiguas y final de drenaje. Una lista genérica de prioridades no sustituye las ecuaciones y ejemplos del contrato final.

## Escenarios de revisión de M0

1. Productor ALU seguido de consumidor; luego load-use y store dependiente, mostrando cuándo está disponible cada valor según la memoria elegida.
2. Branch tomado con escritura y HALT jóvenes: ninguno debe producir efecto.
3. Pausa y STEP con WB y store pendientes: los ciclos de comunicación no los adelantan.
4. HALT con instrucciones anteriores: no se informa fin hasta drenar, también en STEP.
5. Recarga más corta y carga interrumpida: el contrato decide qué se conserva y prohíbe ejecución parcial.

Para cerrar [US-002](../M0/README.md#us-002) se adjuntarán cartas de ciclos que incluyan PC/instrucción/valid de cada etapa y efectos de MEM/WB. Todavía no se presentan esas cartas como calculadas: dependen de aceptar latencias y control.
