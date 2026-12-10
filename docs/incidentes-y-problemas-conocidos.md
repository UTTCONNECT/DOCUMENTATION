# Incidentes y problemas conocidos

Registro de incidentes externos y limitaciones que afectaron el desarrollo o
la entrega de UTT Connect durante la Unidad 2. Complementa la sección 14 de
`Documentacion_Pruebas_UTT_Connect.pdf`.

## I-01 · Dominios institucionales y habilitación temporal de gmail

**Descripción.** El acceso por enlace mágico estaba planeado solo para
`@uttcampus.edu.mx` y `@utt.edu.mx`. El envío de correo requería autorización
y configuración de la universidad sobre el dominio, lo que impedía completar
el flujo en la demostración.

**Decisión.** Se habilitó también `@gmail.com` para pruebas y para una posible
autorización futura de la universidad. La lista quedó centralizada en
`ALLOWED_EMAIL_DOMAINS` (backend) y en el validador del frontend.

**Implicación.** Gmail es una medida temporal de demostración. En producción
debe restringirse a los dominios institucionales autorizados.

## I-02 · Fechas de creación en Jira

**Descripción.** Las tareas se planificaron con fecha de creación del
**02/12/2026** y fecha límite del **08/12/2026**. Al registrarlas en Jira
Cloud, la plataforma asignó la fecha de creación real (**10/12/2026**) porque
la API de Jira no permite fijar el campo `Created` al crear o importar issues.

**Decisión.** Se conservaron las fechas planificadas como referencia en la
documentación y en los CSV, y en Jira se mantuvo la fecha límite 08/12/2026.
Las tareas quedaron asignadas y marcadas como **Listo**.

**Implicación.** La fecha de creación en Jira no coincide con la planeación.
Es una limitación de la herramienta. Para futuros imports se recomienda usar
el importador de administración con mapeo explícito de la columna `Created`.

## I-03 · Credenciales de Firebase

El enlace mágico depende de Firebase Authentication. Sin credenciales o con el
dominio aún no autorizado, el envío real de correo no puede completarse. Las
pruebas simulan el servicio y el flujo incluye un campo de respaldo para pegar
un `idToken` manual durante la configuración.

## I-04 · Adjuntos y almacenamiento

El backend no expone subida de archivos: los adjuntos se manejan como URL
pública con límite de 10 MB. No se aceptan `blob:` ni data URLs.

## I-05 · Pruebas sin base de datos real

Las suites usan mocks de TypeORM y un `DataSource` simulado. Esto hace las
pruebas rápidas y estables, pero no valida migraciones, restricciones SQL ni
transacciones reales. Se recomienda una suite de integración con PostgreSQL en
contenedor para la siguiente etapa.

## I-06 · Cobertura parcial

La cobertura global del backend es cercana al 41 %, concentrada en servicios,
guardas y utilidades. Controladores, módulos y arranque no están cubiertos. No
se declara una cobertura total; el objetivo de la Unidad 2 fue estabilizar y
automatizar las suites existentes.
