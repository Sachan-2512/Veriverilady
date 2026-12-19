# Arquitectura

[Índice](../../README.md) · [PRD](../../PRD.md) · [M0](../M0/README.md)

| Documento | Contenido |
| --- | --- |
| [Sistema](sistema.md) | Responsabilidades, fronteras y escenarios que deben resolver los contratos. |
| [ISA](isa.md) | Matriz de las 32 instrucciones y casos básicos que guían su verificación. |

La matriz ISA delimita instrucciones y casos de verificación. El documento de sistema contiene el diseño conceptual y será la ubicación de los contratos de puertos, latches, memoria y cartas de ciclos resultantes de US-002. Las decisiones y sus razones se conservan en los ADRs.

El [recorrido de US-002](../M0/README.md#recorrido-us-002) indica en qué orden completar los diagramas, interfaces, políticas y cartas de ciclos, y cómo comprobar su consistencia con los ADRs.

Para continuar, consultar el [estado actual de M0](../M0/README.md#retomar): la primera salida es el contrato concreto de memoria en `sistema.md`.
