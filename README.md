# AEV | Asistente de Rematrículas — v0.13.0

Aplicación web estática para apoyar la revisión académica del programa Administración de Empresas Virtual (AEV).

## Archivos de la aplicación
- `index.html`: aplicación para el equipo. Los usuarios solo cargan el SHACRSE.
- `cupos-data.js`: base compartida de grupos validada contra la Proyección 202710 AEV. Debe estar en la misma carpeta que `index.html`.

## Publicación inicial
1. Publica `index.html` y `cupos-data.js` en la misma carpeta del alojamiento HTTPS.
2. Mantén la herramienta privada `actualizar-cupos.html` fuera del sitio público.
3. Los usuarios ingresan a la dirección publicada y cargan únicamente el historial SHACRSE. La aplicación lee automáticamente `cupos-data.js`.

## Actualización de cupos (solo administrador)
Se entrega por separado el archivo `actualizar-cupos.html`, dentro del paquete privado `AEV_Actualizador_Cupos_Admin_v0_13.zip`.

1. Conserva ese paquete solo en el equipo del administrador. No publiques ni distribuyas la herramienta de actualización.
2. Abre `actualizar-cupos.html` localmente en Chrome o Edge. Requiere acceso a `cdn.jsdelivr.net` para cargar SheetJS.
3. Selecciona la nueva base RmaCupos.
4. Pulsa `Validar y preparar nueva base`. El proceso cruza `CODIGO_MATERIA + GRUPO + SECCION` contra `Código Banner + NRC + Grupo` de la Proyección AEV 202710.
5. Descarga el nuevo archivo `cupos-data.js`.
6. Reemplaza `cupos-data.js` en el alojamiento web junto a `index.html`. No es necesario cambiar el HTML ni pedir a los usuarios que carguen RmaCupos.

**Control de acceso:** esta aplicación es estática y no puede proteger credenciales ni controlar por sí sola quién escribe en el servidor. La restricción efectiva se hace mediante permisos del alojamiento (repositorio, hosting o almacenamiento): solo la cuenta del administrador debe tener permiso para reemplazar `cupos-data.js`. La herramienta privada de actualización no se publica.

## Menú superior
La navegación permite ir a Inicio, Bases, Cargar SHACRSE, Resultado, Materias pendientes, Electivas, Inscripción sugerida, Auditoría y Exportar. Las secciones de resultados aparecen en el menú después de analizar un SHACRSE.

## Bases incorporadas
- Pensum: 50 asignaturas.
- Catálogo de electivas: 30 opciones.
- Proyección 202710: 1.118 combinaciones Código + NRC + Grupo y horarios de encuentros sincrónicos O–T.
- Base RmaCupos inicial: grupos filtrados mediante la proyección a partir de `RmaCupos20261208.xlsx` (actualizada 2026-12-08): 1.118 grupos coincidentes y 928 grupos excluidos por no estar en la proyección.

## Consideraciones
- El actualizador incluido valida RmaCupos contra la Proyección 202710 integrada. Al cambiar el periodo o la proyección, también se debe actualizar el mapa de proyección de `index.html` y del actualizador.
- El SHACRSE se procesa localmente en el navegador y no se envía a un servidor. La base `cupos-data.js` es compartida y se carga desde el mismo alojamiento de la aplicación.
- Si la red institucional bloquea `cdn.jsdelivr.net`, deberá autorizarse el dominio o empaquetarse SheetJS dentro del sitio.
- La aplicación no incorpora autenticación institucional; la administración de publicación debe mantenerse en el servicio de alojamiento autorizado.
