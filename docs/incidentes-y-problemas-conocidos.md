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

## I-07 · Problemas de diseño y fidelidad con Figma

**Descripción.** Durante la implementación de la interfaz se detectaron
diferencias entre el diseño de Figma y lo que se estaba construyendo:
espaciados, jerarquía tipográfica, colores y estados, comportamiento
responsivo y algunos componentes que no correspondían al mockup. Corregir
esas diferencias requirió varias iteraciones y rehacer pantallas, lo que
provocó demora en la entrega del frontend.

**Decisión.** Se trabajó en ajustes sucesivos para acercar la implementación
al diseño de referencia. Las capturas de las pantallas trabajadas se anexan en
[`assets/diseno`](./assets/diseno) como evidencia del proceso y del estado
visual.

**Implicación.** El resultado final mejoró respecto a la primera versión, pero
pueden persistir diferencias menores con Figma. Se recomienda una revisión
visual contra el archivo de diseño antes de la entrega final.

## I-08 · Autoría en el historial de Git

**Descripción.** El historial del repositorio frontend muestra principalmente
commits de Meredith, aunque el trabajo fue en conjunto. La causa es que el
flujo de integración concentró los commits en una sola cuenta: el equipo
trabajó en pair programming, revisión y aportes por módulo, pero no todos
tenían Git/permisos configurados y no se usaron trailers `Co-authored-by`.

**Decisión.** La distribución real del trabajo se documentó en Jira
(UC-134 a UC-148) por módulo y responsable. El historial de Git no debe
interpretarse como autoría exclusiva.

**Implicación.** Para futuros trabajos se recomienda que cada integrante
commitee desde su cuenta y que se usen trailers `Co-authored-by` cuando el
trabajo sea conjunto.
