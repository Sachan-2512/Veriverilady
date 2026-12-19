# ADR-001 - Memorias, latencias y accesos

Estado: **propuesto**, 2026-12-18.

**Historias relacionadas:** [US-004](../requirement/M1/README.md#us-004), [US-007](../requirement/M2/README.md#us-007), [US-008](../requirement/M3/README.md#us-008), [US-009](../requirement/M3/README.md#us-009), [US-015](../requirement/M5/README.md#us-015).

## Contexto

El pipeline y la depuración requieren memorias de instrucciones y datos con latencias explícitas. La consigna no fija su capacidad ni tecnología. Cambiar una lectura combinacional por una síncrona modifica cuándo están disponibles instrucción y dato de load; no es un reemplazo transparente.

La memoria DDR externa queda fuera del alcance documentado del proyecto.

## Alternativas

| Alternativa | Beneficio | Costo o riesgo |
| --- | --- | --- |
| LUTRAM inferida, lectura combinacional | Modelo de cinco etapas directo y simulación sin IP. | Consumo de LUTs y camino de lectura/forwarding que debe medirse. |
| BRAM inferida o IP, lectura síncrona | Usa memoria dedicada y escala mejor. | Alinear sus salidas registradas con IF/ID y MEM/WB, incluyendo enable, valid y lectura de debug. |

## Propuesta

Separar lógicamente IMEM y DMEM y comenzar evaluando **256 palabras de 32 bits por memoria, direccionamiento por bytes y little-endian**. Proponer LUTRAM combinacional como primera alternativa por simplicidad del contrato; compararla con BRAM antes de aceptar la tecnología si el equipo prefiere memoria dedicada. La capacidad es un parámetro propuesto, no una exigencia de la consigna.

No se propone usar DDR externa. El core debe validar la dirección efectiva completa antes de indexar, para no convertir fuera de rango en un alias. Se propone rechazar media palabra/palabra desalineadas y accesos fuera de rango con causa observable y sin efectos de la instrucción inválida, en lugar de redondear direcciones.

Las escrituras de byte/media palabra preservan vecinos. La lectura de depuración se arbitra con ejecución detenida; no debe producir efectos de memoria usada. La disponibilidad del dato determina las rutas de forwarding y stalls de ADR-002.

## Consecuencias y cierre

La alternativa elegida se comprueba en los bloques de M1 y con mediciones del pipeline desde M2; las opciones de inferencia/IP quedan registradas para reproducción. Si se adopta BRAM, su latencia y salidas deben incorporarse al contrato antes de integrar el pipeline; un cambio posterior actualiza latches, riesgos, snapshot y pruebas juntos.

**Cierre de diseño en M0:** fijar capacidad, mapa y tecnología, latencia exacta por puerto, comportamiento durante pausa/reset, máscara y política de errores. Documentar la lectura concurrente y el modo de colisión, aunque los estados de control deban impedir casos no admitidos. El contrato se incorpora a [sistema.md](../requirement/architecture/sistema.md).

**Verificación posterior:** [US-004](../requirement/M1/README.md#us-004) comprueba los bloques; [US-008](../requirement/M3/README.md#us-008) comprueba los accesos integrados y [US-017](../requirement/M5/README.md#us-017) el cierre temporal del sistema completo. Sus resultados no se dan por realizados al elegir la memoria.
