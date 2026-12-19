# ADR-003 - Transporte, protocolo y snapshot

Estado: **propuesto**, 2026-12-18.

**Historias relacionadas:** [US-011](../requirement/M4/README.md#us-011), [US-013](../requirement/M4/README.md#us-013), [US-014](../requirement/M5/README.md#us-014), [US-015](../requirement/M5/README.md#us-015), [US-016](../requirement/M5/README.md#us-016).

## Contexto

Hardware y aplicación deben interpretar los mismos bytes, detectar cargas inválidas y recuperar transferencias interrumpidas. UART convierte bits en bytes; la Debug Unit define su significado. El protocolo de calculadora existente no cubre programas o snapshots.

## Alternativas

| Alternativa | Beneficio | Costo |
| --- | --- | --- |
| Comando y longitud sin integridad | Hardware pequeño. | No detecta corrupción de payload; requiere igualmente timeout y recuperación. |
| Tramas binarias con versión, longitud e integridad | Detecta errores definidos y evita ambigüedad de tamaños. | Decoder, comprobación y resincronización adicionales. |
| Texto delimitado | Diagnóstico manual sencillo. | Más bytes y parsing para programas/estado binario. |

## Propuesta

Partir de **19200 baud, 8N1**, con una solicitud pendiente y respuestas explícitas. Son parámetros iniciales para evaluar la UART del TP2, no una decisión ya aceptada. La propuesta es un protocolo binario con longitud, versión y comprobación de integridad; comparar checksum simple y CRC antes de fijar algoritmo y costo. No se prometen detecciones que el algoritmo elegido no garantice.

Separar transporte, recepción de comandos, carga, ejecución y serialización. Las capacidades mínimas son identificar versión/estado, cargar, RUN, STEP, pausar/cancelar, reiniciar y leer estado/memoria. Se asignarán bytes y nombres de comandos después de cerrar estados y política de recarga.

La especificación deberá incluir formato completo de solicitudes/respuestas, tamaños máximos, orden de bytes, errores, estados válidos, timeout y recuperación. Longitud y checksum/CRC solos no definen cómo resincronizar después de un truncado: se debe elegir y probar delimitación/escape o un mecanismo equivalente.

Un snapshot se obtiene con el núcleo estable; identifica esquema y ciclo, y comprende PC, causa/estado, 32 registros y todos los campos declarados de los cuatro registros intermedios con valid. El formato de memoria usada depende de ADR-004. Se proponen lecturas por bloques para evitar un buffer de tamaño arbitrario; debe mantenerse la coherencia entre bloques o identificarse una nueva captura.

No se reintenta STEP, RUN o carga automáticamente tras perder una respuesta sin definir idempotencia o detección de duplicados. El operador debe poder consultar estado o reiniciar una transacción mediante una secuencia documentada.

## Consecuencias y cierre

La UART actual debe evaluarse para tramas, bytes consecutivos, TX ocupado y errores. Puede requerir adaptación sin cambiar su responsabilidad de transporte. Una simulación que inyecta bytes después de RX no cubre la línea serie.

Para aceptar: formato byte a byte, integridad, sincronización, tamaños, timeout exactos y ejemplos de ida/vuelta para todos los comandos y errores. Calcular presupuesto de carga/snapshot y congelar layout con las interfaces de pipeline. Hasta entonces [US-002](../requirement/M0/README.md#us-002) no está cerrada ni se puede implementar un codec definitivo contra este borrador.
