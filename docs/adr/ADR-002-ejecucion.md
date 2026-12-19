# ADR-002 - Ejecución, riesgos, HALT y errores

Estado: **propuesto**, 2026-12-18.

**Historias relacionadas:** [US-007](../requirement/M2/README.md#us-007), [US-009](../requirement/M3/README.md#us-009), [US-010](../requirement/M4/README.md#us-010), [US-011](../requirement/M4/README.md#us-011), [US-012](../requirement/M4/README.md#us-012).

## Contexto y alternativas

Un paso es un ciclo y el clock no debe intervenirse. El control de ejecución se realiza mediante habilitación del estado, manteniendo UART/debug activos. La red de reloj por comandos queda excluida por los requisitos; falta concretar qué habilitaciones y prioridades recibe cada componente.

Para cambios de flujo se comparan todos los saltos en EX frente a adelantar JAL a ID. La segunda alternativa reduce su penalización, pero agrega prioridades entre redirecciones de distintas edades. Se propone **resolver inicialmente todos en EX** y documentar el costo tras elegir memoria.

Para HALT se comparan una palabra exacta custom-0 y una convención educativa basada en EBREAK. Se propone **`0x0000000B` exacta**, con alias de software `halt`, sin atribuirle semántica estándar. No basta decodificar solo su opcode: otras palabras no son automáticamente HALT. EBREAK/ECALL y otras instrucciones fuera del subconjunto no se anuncian como implementadas.

## Propuesta de comportamiento

- Estado operativo distinguible: sin programa válido, listo/pausado, ejecutando, drenando y terminal con causa. Una pausa puede conservar instrucciones en vuelo; vacío no significa por sí solo fin de programa.
- RUN habilita avance continuo. STEP desde un estado permitido habilita un único ciclo, también durante stall o drenaje; se requieren pasos adicionales si aún hay trabajo.
- Pausa congela PC, latches, escrituras de WB/DMEM y contadores del core. No congela la UART ni el controlador de debug. Reset tiene efecto aun con core pausado.
- Forwarding/bypass y stall siguen la disponibilidad real de ADR-001. El productor válido más reciente tiene prioridad y x0 no es productor. Se propone detectar fuentes realmente utilizadas para evitar stalls por bits de inmediato.
- Un salto tomado invalida las instrucciones jóvenes del camino descartado. Un HALT o error especulativo también se descarta; no detiene de forma anticipada.
- HALT válido detiene nuevas admisiones, descarta instrucciones posteriores y deja terminar las anteriores. Fin normal requiere todos los valid en cero y ausencia de efectos pendientes.
- Se propone informar ilegal/fetch inválido/acceso de datos inválido como terminación con causa; no implementar CSRs ni manejadores privilegiados en esta entrega. Una instrucción inválida no produce efectos y las más antiguas deben completar conforme al contrato.
- Sin HALT y con caída fuera de la longitud cargada se propone error de fetch. Para un bucle se propone PAUSE y una cancelación explícita que deje de buscar y drene lo admitido; no un watchdog obligatorio en la primera entrega.

## Riesgos y cierre

Habilitación incompleta puede repetir un store o adelantar WB durante una transferencia. Las prioridades entre error antiguo, redirección, HALT, stall, pausa y reinicio deben quedar en una tabla/equaciones y cartas de ciclos, no inferirse de esta descripción.

Para aceptar: confirmar la palabra de parada y la matriz de estados/comandos, definir cancelación frente a HALT y reinicio, ubicar detección de errores y fijar prioridades por antigüedad con ADR-001. Establecer qué efectos sobreviven al cancelar. Las pruebas de [US-009](../requirement/M3/README.md#us-009), [US-010](../requirement/M4/README.md#us-010), [US-011](../requirement/M4/README.md#us-011) y [US-012](../requirement/M4/README.md#us-012) cubrirán estos casos.
