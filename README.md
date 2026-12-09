# AEV | Asistente de Rematrículas v0.5.0

## Qué se carga
1. **Historial SHACRSE** de cada estudiante.
2. **Base RmaCupos** del periodo que se quiere consultar.

## Qué queda incluido en la aplicación
- Pensum regular de **Materias AEV.xlsx**: 50 asignaturas codificadas y totales de créditos por semestre.
- Catálogo de **Plantilla para revisión de materias.xlsx**: 30 opciones de electivas.

Estas dos bases están incorporadas en el código de `index.html`; no deben cargarse cada vez.

## Cómo usarla
1. Descomprime el ZIP.
2. Abre `index.html` en Chrome o Edge.
3. Carga el SHACRSE individual y el Excel RmaCupos del periodo.
4. Pulsa **Analizar estudiante**.
5. Revisa las materias pendientes, el número de grupos disponibles y abre el detalle para consultar grupo, cupos, sección y horario.
6. Exporta el resultado a Excel si necesitas conservar el análisis.

## Reglas aplicadas
- Nota igual o superior a **3,0**: asignatura aprobada.
- Nota definitiva mayor que 0 e inferior a 3,0, sin otro intento aprobado: **Repetir**.
- Sin registro en SHACRSE: **Falta por cursar**.
- Solo registros 0,0 o sin nota definitiva: se separan en una sección informativa y no se incluyen como materias pendientes para matricular.
- Las asignaturas aprobadas del catálogo de electivas cuentan para el requisito de siete. La aplicación permite seleccionar únicamente las electivas adicionales necesarias para completar siete.
- Los cupos se calculan como `CUPO_MAX_GRUPO - CUPO_ASIGNADO_GRUPO` y se consolidan por periodo, código y grupo para no duplicar registros por segmento horario.
- Se muestran como disponibles grupos con cupo positivo y estado activo (`A`/`ACTIVE`/`ACTIVO`/`ABIERTO`).

## Consideraciones
- Los archivos se procesan localmente en el navegador; esta versión no incluye autenticación ni almacenamiento compartido.
- El lector de Excel se carga desde `cdn.jsdelivr.net`; se requiere acceso a ese dominio desde la red donde se utilice.
- Los datos del pensum y del catálogo quedan fijos en esta versión. Si cambia alguno de esos archivos fuente, se debe actualizar el contenido integrado en la aplicación.
- La oferta RmaCupos sí se carga por periodo para consultar los grupos vigentes.
- El resultado es apoyo a la gestión y requiere validación académica antes de formalizar matrícula.
