# Pruebas y aseguramiento de calidad — UTT Connect

Este apartado concentra la documentación de pruebas de la Unidad 2 para los
repositorios `utt_connect-backend` y `utt_connect-frontend`.

## Documentos

| Documento | Contenido |
| --- | --- |
| [Documentacion_Pruebas_UTT_Connect.pdf](./Documentacion_Pruebas_UTT_Connect.pdf) | Plan de pruebas, casos, matriz de la rúbrica, pruebas unitarias, integración, E2E, seguridad, defectos, CI/CD, evidencias e incidentes |
| [Manual_Usuario_UTT_Connect.pdf](./Manual_Usuario_UTT_Connect.pdf) | Guía de uso: acceso, muro, directorio, mensajes, notificaciones, perfil y administración |

## Resumen de ejecución

| Suite | Resultado |
| --- | --- |
| Backend · unitarias (`npm test -- --ci`) | 19 suites · 86 pruebas aprobadas |
| Backend · integración/API (`npm run test:e2e -- --ci`) | 1 suite · 7 pruebas aprobadas |
| Backend · cobertura (`npm test -- --ci --coverage`) | 40.76 % statements |
| Frontend · unitarias (`npx ng test --watch=false`) | 11 archivos · 31 pruebas aprobadas |
| Backend · build (`npm run build`) | Correcto |
| Frontend · build (`npm run build`) | Correcto |

## Automatización

- `utt_connect-backend/.github/workflows/ci.yml`
- `utt_connect-frontend/.github/workflows/ci.yml`

Ambos pipelines ejecutan instalación, compilación y pruebas en cada push y
pull request hacia `main`/`master`.

## Incidentes y problemas conocidos

Ver [incidentes-y-problemas-conocidos.md](./incidentes-y-problemas-conocidos.md),
que incluye la restricción de dominios institucionales, la habilitación
temporal de `@gmail.com` y las fechas de creación en Jira.
