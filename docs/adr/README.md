# Decisiones arquitectónicas

Revisión R1, 2026-12-19. Los seis ADRs están **propuestos** por las decisiones técnicas aún abiertas. El [estado de M0](../requirement/M0/README.md#retomar) reúne las propuestas y define desde dónde continuar.

Nexys 4 DDR disponible, Verilog, Linux Zorin/Mint, Vivado 2024.2, TUI, STEP de un ciclo y ejecución sin compuertas en el clock son condiciones definidas. El estado propuesto se aplica al diseño restante.

[PRD](../PRD.md) · [Arquitectura](../requirement/architecture/sistema.md) · [Milestones](../README.md#milestones)

| ID | Tema | Estado | Bloquea |
| --- | --- | --- | --- |
| [ADR-001](ADR-001-memorias.md) | Memorias, latencias y accesos | Propuesto | Campos de pipeline, loads/stores, forwarding y debug. |
| [ADR-002](ADR-002-ejecucion.md) | Ejecución, riesgos, HALT y errores | Propuesto | Control de core, RUN/STEP y finalización. |
| [ADR-003](ADR-003-protocolo.md) | Transporte, protocolo y snapshot | Propuesto | Debug Unit y cliente PC. |
| [ADR-004](ADR-004-reprogramacion.md) | Carga, recarga y memoria usada | Propuesto | Loader, estado inicial y volcado de memoria. |
| [ADR-005](ADR-005-herramientas.md) | Reutilización, herramientas y aplicación | Propuesto | Contratos de bloques, construcción, simulación y traducción. Biblioteca TUI antes de US-016. |
| [ADR-006](ADR-006-plataforma-clock.md) | Clock/reset e integración Nexys 4 DDR | Propuesto | Configuración inicial de top, constraints y UART. Comprobaciones físicas en M1 y cierre temporal en M5. |

## Ciclo de vida

Propuesto significa que hay una alternativa recomendada para discutir. Aceptado requiere registrar acuerdo del equipo, fecha, alternativa y pendientes no bloqueantes. Rechazado conserva razones. Reemplazado enlaza al nuevo ADR; no se borra el historial ni se cambia silenciosamente una decisión aceptada.

No se necesita implementar una decisión para aceptarla. Su realización y evidencia se siguen por historias y requisitos. Antes del RTL afectado se deben resolver los pendientes bloqueantes del ADR y fijar el contrato correspondiente. No hace falta aceptar ahora decisiones de detalle que no bloquean el siguiente trabajo.

Las versiones efectivas de OS/dependencias, la identificación física y las mediciones se registran al ejecutar sus historias de M1–M5. Cada ADR distingue esas comprobaciones de sus decisiones de M0; los resultados futuros no se exigen como evidencia previa para cerrar el diseño. Un detalle diferido identifica la historia que lo resuelve y el contrato que debe respetar.
