# Registro de incrementos y evidencia

[Índice](../README.md) · [PRD y acuerdo de evidencia](../PRD.md)

Cada changelog explica un resultado concreto que hace avanzar el TPF y permite comprobarlo: una capacidad implementada, integración, corrección, prueba, medición o entregable de ingeniería. En M0 también cuenta una especificación, contrato o decisión justificada que ya quedó definida y comprobada.

La estructura incluye un archivo por historia, con la misma numeración y pertenencia que su definición. El archivo permanece vacío hasta que existe un incremento que documentar:

```text
changelogs/
  Mx/
    EP-xx/
      US-xxx.md
```

## Qué registrar

El registro debe permitir entender qué quedó resuelto, por qué y con qué evidencia. Como guía, usar las siguientes secciones y omitir las que no aporten información:

- **Objetivo y alcance:** capacidad o definición incorporada y alcance real del resultado.
- **Cambios realizados y motivo:** solución concreta, ubicación de los artefactos y problema que resuelve.
- **Criterios de aceptación:** relación entre el incremento, los criterios originales y su evidencia, sin volver a definirlos. Usar referencias calificadas y enlazadas, por ejemplo [US-011/AC1](../requirement/M4/README.md#us-011-ac1).
- **Diseño y decisiones:** explicación técnica necesaria para comprender la solución y enlaces a los ADRs pertinentes.
- **Verificación realizada:** escenario o revisión ejecutados, resultado esperado y obtenido, y evidencia reproducible.
- **Límites conocidos:** restricciones técnicas, cobertura parcial y condiciones que afectan al resultado.

Una historia puede acumular varios incrementos. Separarlos por fecha o iteración cuando ayude a seguir resultados distintos; cada entrada debe aportar su propio resultado y verificación. Un avance parcial identifica la parte comprobada sin declarar cumplido el criterio completo.

## Qué queda fuera

Los pedidos, conversaciones, intervenciones del asistente, aprobaciones personales y recordatorios de revisión no forman parte del changelog. Tampoco se crean entradas por reorganizar carpetas, renumerar IDs, corregir enlaces, retocar redacción o describir un plan futuro. Si una modificación documental resuelve una limitación técnica, registrar la definición o contrato resultante y su comprobación.

La planificación y el estado de revisión pertenecen a los requerimientos; las decisiones y su estado, a los ADRs. Los changelogs enlazan esos documentos cuando aportan contexto al incremento, sin repetir listas de tareas pendientes. Modificar el propio registro no constituye otro incremento.

## Evidencia

Para cada ejecución se indica fecha, versión/configuración del diseño, herramientas/versiones, programa o semilla, comando, esperado, obtenido, resultado y log/reporte. En placa también se registran placa, bitstream, puerto y baudrate. Se distinguen pruebas de software, simulación RTL, síntesis, implementación y prueba física; pendiente o SKIP no cuentan como PASS. Una comprobación documental identifica los documentos, el alcance contrastado y el resultado obtenido.

Los criterios se consultan en el documento del milestone. Un archivo vacío solo reserva la ubicación de la historia; se completa cuando el resultado y su evidencia existen.
