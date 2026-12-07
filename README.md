# ReempTrack · Seguimiento de reemplazos docentes

Aplicación web sin servidor para controlar los cuatro pasos de cada reemplazo docente: notificar al docente reemplazante, activar el aula virtual antes de la clase, desactivarlo después de la clase y enviar el correo de pago cuando corresponde (`notificar → activar → desactivar → correo de pago`).

- Aplicación publicada: https://nageardu2308.github.io/reemptrack/
- Repositorio: https://github.com/nageardu2308/reemptrack
- Construida con: Antigravity (agente de IA de Google)
- Datos de ejemplo: ficticios ([reemplazos_ficticios.csv](reemplazos_ficticios.csv)), también embebidos en `index.html`.

## Cómo ejecutarla

### Opción 1: en tu computadora (sin instalar nada)
1. Descarga el repositorio (botón **Code → Download ZIP**) y descomprímelo.
2. Haz doble clic en `index.html`. Se abrirá directamente en tu navegador (Chrome, Edge o Firefox).
3. En la primera apertura se cargan automáticamente los 36 reemplazos de ejemplo incluidos dentro de `index.html`.
4. Ajusta la **«Fecha de corte»** en la cabecera para evaluar los estados y alertas a una fecha específica. El botón **«Hoy»** la devuelve a la fecha actual.

### Opción 2: GitHub Pages
1. Sube `index.html` (y, si deseas, los CSV de ejemplo) a un repositorio de GitHub.
2. En el repositorio, entra a **Settings → Pages**, elige la rama `main` y la carpeta `/ (root)`, y guarda.
3. En uno o dos minutos la aplicación quedará disponible en `https://<tu-usuario>.github.io/<repositorio>/`.

No requiere servidor, base de datos ni claves de API.

## Pestañas y uso

La aplicación está organizada en **4 pestañas**:

1. **Resumen**
   - Muestra los 7 indicadores principales: **Total de reemplazos**, **Por notificar** (resalta los que tienen clase en 3 días o menos), **Por activar**, **Por desactivar**, **Correo de pago pendiente**, **Cerrados** y **Horas a pagar** (con detalle de horas pendientes de correo).
   - Al hacer clic en cualquier indicador, la app abre la pestaña **Seguimiento** con ese filtro aplicado.
   - Incluye además una tabla de **Avance por escuela** (clic en una escuela para filtrarla en Seguimiento) y un listado de **Próximas acciones prioritarias** (incluyendo los reemplazos «Por notificar» cuya clase es en 3 días o menos).

2. **Seguimiento**
   - **Filtros por botones con contador:** botones para cada **estado** (`Todos`, `Por notificar`, `Por activar`, `Activado (clase próxima)`, `Por desactivar`, `Por enviar correo de pago`, `Cerrado`) y para cada **escuela** (`Todas` y cada escuela detectada), además de **búsqueda libre** (docente, curso, ID, lugar, justificación, quien notificó) y el botón **«Limpiar filtros»**.
   - **Columna Pasos:** muestra el progreso en orden: `Notificado (fecha · quién)` → `Activado` → `Desactivado` → `Correo pago`.
   - **Acciones por fila:**
     - **✉ Correo al reemplazante** (en estado *Por notificar al reemplazante*): abre el diálogo con selector **«Envía»** (`Directora de departamento` o `Asistente administrativa`, ajustando la firma), agrupa automáticamente todas las sesiones pendientes del mismo reemplazante, curso y grupo en una tabla, ofrece **«Copiar con tabla»** (copia en HTML para pegar directo en Outlook con bordes de tabla) además de copia en texto, y **«Marcar notificado»** guarda `fecha_notificacion` y `notificado_por` en todas las sesiones incluidas (con opción **«Deshacer»**).
     - **✉ Correo activar / desactivar / pago**: genera el asunto y mensaje del paso correspondiente. Permite editarlo, copiarlo al portapapeles o abrirlo directamente en **Outlook institucional (Microsoft 365)**, **Outlook.com / Hotmail**, **Gmail** o el programa de correo configurado en la PC (la app recuerda tu elección).
     - **✓ Marcar …**: registra el paso como completado usando la fecha de corte actual (y completa `mes_pago` al marcar el correo de pago si estaba vacío). Aparece una notificación con botón **«Deshacer»**.
     - **🗑**: elimina el reemplazo (con confirmación y opción de deshacer).

3. **Registrar**
   - Formulario dedicado para registrar un nuevo reemplazo con las mismas validaciones del CSV. Los registros nuevos comienzan en estado **Por notificar al reemplazante**.
   - Sugiere automáticamente el siguiente ID (`R037`, `R038`…) y carga listas desplegables desde los datos existentes y de ejemplo (filtrando cursos según la escuela). Si necesitas un valor nuevo, elige **«Otro (escribir nuevo)…»**.

4. **Datos**
   - **Cargar CSV:** permite seleccionar o arrastrar un archivo `.csv` (separado por coma o punto y coma, en UTF-8 o ANSI de Excel). Es compatible con archivos de 16 columnas que aún no incluyan `fecha_notificacion` y `notificado_por`: los reemplazos que ya tienen `fecha_activacion` se consideran automáticamente notificados.
   - **Exportar CSV:** descarga los datos actuales en formato compatible con Excel (UTF-8 con BOM), incluyendo las columnas `fecha_notificacion` y `notificado_por`.
   - **Restaurar datos de ejemplo:** vuelve a cargar los 36 reemplazos ficticios embebidos en `index.html`.
   - **Panel de filas no cargadas:** si el CSV contiene filas inválidas, no se cargan y se listan con su **número de línea** y el **motivo** exacto del rechazo.

Todos los cambios se guardan automáticamente en el navegador (`localStorage`) para que no se pierdan al recargar. Usa **«Datos → Exportar CSV»** para respaldarlos o trasladarlos a otro equipo.

## Reglas de estado

Sea `C` la fecha de corte. Un paso cuenta como completado si tiene una fecha registrada menor o igual a `C`:

| Condición | Estado |
|---|---|
| Sin fecha de notificación (ni fecha de activación previa) | **Por notificar al reemplazante** (con alerta si la clase es en 3 días o menos, hoy o ya pasó) |
| Notificado, sin fecha de activación (o posterior a `C`) | **Por activar** (con alerta si la clase es hoy, mañana o ya pasó) |
| Activado, sin desactivar y la clase es en `C` o después | **Activado (clase próxima)** |
| Activado, sin desactivar y la clase fue antes de `C` | **Por desactivar** |
| Desactivado, tipo `Pago` y sin correo de pago | **Por enviar correo de pago** |
| Desactivado y tipo `Compensación`, `No pago` o `Marcación`; o tipo `Pago` con correo enviado | **Cerrado** |

## Validaciones

Tanto en la carga de CSV como en el formulario de registro se rechazan registros con:
- Campos obligatorios vacíos (`id`, `docente_titular`, `escuela`, `curso`, `grupo`, `docente_reemplazo`, `fecha`, `hora_inicio`, `hora_fin`, `lugar`, `justificacion`, `tipo_pago`).
- Fechas inexistentes o fuera del formato `AAAA-MM-DD` (también en `fecha_activacion`, `fecha_desactivacion`, `fecha_correo_pago` y `fecha_notificacion`).
- Horas fuera del formato `HH:MM` o con `hora_fin` menor o igual a `hora_inicio`.
- Horas fuera del horario de clases (solo horas completas, entre 07:00 y 23:00).
- Docente reemplazante igual al docente titular.
- `tipo_pago` distinto de `Pago`, `Compensación`, `No pago` o `Marcación` (insensible a tildes y mayúsculas).
- `notificado_por` (cuando se incluye) distinto de `Directora de departamento` o `Asistente administrativa`.
- Duplicados: `id` repetido, o mismo docente titular, curso, grupo, fecha y hora de inicio.
- Choque de horario: mismo docente reemplazante con horarios superpuestos en la misma fecha.
- Filas del CSV con distinta cantidad de columnas que el encabezado.

## Formato del CSV
`id, docente_titular, escuela, curso, grupo, docente_reemplazo, fecha (AAAA-MM-DD), hora_inicio, hora_fin (HH:MM), lugar, justificacion, tipo_pago (Pago | Compensación | No pago | Marcación), fecha_activacion, fecha_desactivacion, fecha_correo_pago, mes_pago, fecha_notificacion, notificado_por`

Las dos últimas columnas (`fecha_notificacion` y `notificado_por`) son opcionales al importar CSV para mantener compatibilidad con archivos anteriores.

El archivo `prueba_datos_invalidos.csv` permite verificar estas reglas: carga la línea válida y rechaza las líneas 3 a 8 indicando línea y motivo.

## Archivos del repositorio
- `index.html`: aplicación web completa (incluye los 36 reemplazos ficticios embebidos).
- `index_v1.html`: copia de respaldo de la primera versión.
- `README.md`: documentación y guía de uso.
- `reemplazos_ficticios.csv`: 36 reemplazos de ejemplo.
- `prueba_datos_invalidos.csv`: archivo de prueba para validaciones de CSV.
