# AEV Rematrículas - Versión institucional v0.15.2

## Archivos públicos
- `index.html`: aplicación web para el equipo.
- `cupos-data.js`: base común de cupos validada.
- `brand-lockup-cafe.png`: composición de marca del Brandbook CAFE.

Los tres archivos deben permanecer en la misma carpeta al publicar la aplicación. El equipo solo carga el SHACRSE individual.

## Criterios académicos de la inscripción sugerida
- La ubicación semestral se infiere como el semestre siguiente al último semestre completamente aprobado, tomando como respaldo el semestre más alto con registros.
- Si V y VI están completamente aprobados, la ubicación sugerida es VII.
- Se consideran asignaturas pendientes o por repetir de todos los semestres.
- La prioridad es lexicográfica por semestre: primero las materias pendientes de los semestres más antiguos, después las del semestre de ubicación y, cuando todavía se puedan aprovechar créditos, las de semestres superiores en orden ascendente.
- Las asignaturas de semestres superiores se identifican en pantalla y en Excel como `Adelanto de semestre`.
- Dentro de cada semestre se favorecen las materias por repetir; se optimiza el uso de créditos y se procura equilibrar los dos bloques, respetando los grupos con cupo y la proyección.
- Las asignaturas aprobadas no se recomiendan; los niveles de inglés conservan su secuencia y no se recomienda un nivel posterior mientras el anterior no esté aprobado definitivamente.
- Cuando el requisito de siete electivas ya está cumplido, no se agrega una electiva adicional; si aún queda capacidad, pueden utilizarse asignaturas regulares de semestres superiores.
- La ubicación semestral continúa siendo editable por el equipo.

## Identidad visual
- Paleta CAFE: fucsia, verde, naranja, negro y blanco.
- BrownStd como primera preferencia tipográfica, con Arial de respaldo.
- No se recrea ni altera el logotipo institucional.

## Uso
Abre `index.html` en Chrome o Edge. Se requiere conexión para cargar SheetJS desde jsDelivr.

## Actualización de cupos
La herramienta privada de actualización se distribuye por separado. No publiques el paquete administrativo ni otorgues permisos de escritura sobre `cupos-data.js` al equipo.
