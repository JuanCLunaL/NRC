# AEV | Asistente de Rematrículas — v0.6.0

## Archivos requeridos en cada consulta
1. Historial académico SHACRSE individual.
2. Base de grupos RmaCupos del periodo 202710.

## Bases internas incluidas
- Pensum AEV (50 asignaturas).
- Catálogo de electivas (30 opciones).
- Proyección 202710 AEV (1.118 combinaciones de Código Banner, NRC y Grupo).

## Validación de oferta
La app solo presenta una fila de RmaCupos cuando coinciden exactamente los tres campos:
- `RmaCupos.CODIGO_MATERIA` = `Proyección.Código Banner`.
- `RmaCupos.GRUPO` = `Proyección.NRC`.
- `RmaCupos.SECCION` = `Proyección.Grupo`.

Las filas que no coinciden se excluyen del resultado y se contabilizan en el mensaje de análisis. El horario sincrónico se recupera de las columnas O:T de la proyección (L, M, W, J, V, S), y se presenta por día y franja horaria.

## Uso
Abre `index.html` en Chrome o Edge, carga SHACRSE y RmaCupos 202710 y selecciona **Analizar estudiante**. No se debe cargar la proyección, Materias AEV ni la plantilla de electivas.

## Nota de actualización
La proyección está incorporada para el periodo 202710. Para usar otra proyección o periodo, se debe actualizar la base interna y la regla de validación; no basta con cargar una RmaCupos de otro periodo.

## Privacidad y dependencias
Los archivos se procesan en el navegador. El lector Excel se carga desde `cdn.jsdelivr.net`, por lo que el navegador requiere acceso a ese dominio. La app no incluye autenticación ni almacenamiento compartido.
