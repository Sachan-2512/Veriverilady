# ADR-004 - Carga, recarga y memoria usada

Estado: **propuesto**, 2026-12-18.

**Historias relacionadas:** [US-012](../requirement/M4/README.md#us-012), [US-013](../requirement/M4/README.md#us-013), [US-014](../requirement/M5/README.md#us-014), [US-015](../requirement/M5/README.md#us-015).

## Alternativas

Para IMEM se comparan borrar toda la memoria, rellenar la cola con HALT o registrar longitud/entrada y bloquear fetch fuera del programa válido. Para DMEM se comparan limpieza por defecto, conservación por defecto o una opción explícita. Para memoria usada se comparan bitmap de palabras escritas y rango de bytes leídos/escritos: el primero evita huecos, el segundo refleja también lecturas, pero puede incluir huecos en su volcado.

## Propuesta

Registrar **longitud de programa y entrada**; iniciar con entrada cero. Impedir ejecución mientras una carga no esté completa y validada. No depender del valor físico de la cola de IMEM para evitar residuos. Una carga puede realizarse en bloques, pero solo su confirmación final habilita ejecución; una carga nueva invalida la anterior antes de escribir. Conservar una imagen anterior ante carga fallida requeriría almacenamiento o protocolo adicional y no se propone para el mínimo.

Se propone admitir carga con núcleo detenido y pipeline vacío; si el usuario está pausado con instrucciones en vuelo debe usar la operación explícita de cancelación/reinicio establecida en ADR-002. No se inicia una carga silenciosamente mientras el core escribe estado.

| Operación propuesta | Programa/IMEM | PC, banco y pipeline | DMEM y memoria usada |
| --- | --- | --- | --- |
| Carga nueva | Invalida programa; escribe imagen; valida al completar. | Reinicia PC/banco, sin instrucciones antiguas. | Limpieza secuencial por defecto y metadatos vacíos. |
| Reinicio de ejecución | Conserva imagen válida y longitud/entrada. | PC a entrada, banco en cero y pipeline vacío. | Limpia para repetir desde el mismo estado inicial. |
| Pausa | Conserva. | Conserva instrucciones en vuelo. | Conserva sin efectos nuevos del core. |
| Reset físico | Invalida el programa a nivel lógico. | Reinicia el estado de control. | No promete valor físico de RAM; la siguiente carga la inicializa. |

Se propone postergar la opción de conservar DMEM hasta que exista una necesidad concreta. Limpiar se hace mediante un recorrido controlado, sin exigir reset masivo de RAM que impida inferencia deseada. La limpieza no cuenta como acceso del programa.

Para memoria usada se propone rango inclusivo de bytes de **accesos de datos exitosos**, tanto lectura como escritura, con un indicador de «sin accesos». El volcado puede incluir huecos dentro del intervalo y debe explicar esa semántica. Accesos inválidos/descartados y lecturas de debug no amplían el rango. Un salto a bytes de programa no cuenta como uso de DMEM.

## Consecuencias y cierre

El loader necesita estados de limpieza y validez; el host debe esperar respuesta antes de ejecutar. El detector de fetch debe usar la dirección completa y longitud, no solo bits de índice. Un fallo durante la carga exige recuperación, no permite ejecutar media imagen.

Para aceptar: cerrar entrada/longitud/unidades, estados y comando de confirmación; confirmar limpieza y definición de memoria usada; acordar respuesta ante carga fallida y límites de recepción con ADR-003. Las pruebas de [US-012](../requirement/M4/README.md#us-012), [US-013](../requirement/M4/README.md#us-013), [US-014](../requirement/M5/README.md#us-014) y [US-015](../requirement/M5/README.md#us-015) verificarán la política con programas más cortos y estado previo no nulo.
