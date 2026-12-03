# Handoff. Dónde quedó cuotapartes-ar

Última sesión: 2026-12-03.

## Hecho
- Spec (`docs/specs/2026-11-19-cuotapartes-ar.md`) y plan (`docs/plans/2026-11-19-cuotapartes-ar.md`) aprobados. C5 pasó a P2.
- Tareas T1 a T12, una por commit. El servicio está desplegado en la VM (2026-11-24) en `~/stack` vía `docker-compose.override.yml`, `healthy` y sin puertos publicados. El valor de IOLDOLAR coincide al sexto decimal con el que publica el banco. La guía de operación es `docs/operar.md`.
- **Cambio `vista-actual-por-fecha`**, cerrado el 2026-12-03. La vista `cafci.cuotaparte_actual` toma la fecha más reciente, en `db/esquema.sql` y en la base real. Comprobado en la VM: orden nuevo en `pg_get_viewdef`, 0 clases con fecha vieja (antes unas 3.806) y los roles `ingesta` y `api_lectura` siguen leyéndola. La ingesta de las 23:00 siguió igual: 3.954 a 3.974 versiones nuevas por noche del 26/11 al 02/12, contra 3.946 a 3.975 antes. C16 a C19 están en la spec principal.
- **`verify-after-changes` y `/code-review`**, corridos el 2026-12-03. 65 tests, ruff limpio y 6 pedidos reales contra datos inventados. El `/code-review` dio un hallazgo importante, que quedó en el backlog (ver abajo), y tres menores, ya arreglados.

## Backlog
- **Guarda de moneda.** El servicio devuelve la moneda de la columna `moneda` y no la compara con `moneda_fondo`. En 341 clases difieren (222 USD/ARS, 45 ARS/USD, 38 USB/USD, 27 USD/USB, 6 USB/ARS y 3 ARS/USB, medido el 2026-11-24). Los fondos que se usan (ARS y USD) traen la misma moneda en las dos, así que **no se hace ahora**. La guarda sería devolver `desconocida` cuando difieren, con su spec y plan. Se retoma si se suma un fondo de esas clases o si el servicio se abre a otros consumidores. Hoy solo hay un chequeo manual en `docs/operar.md`, que no es una guarda automática. Para decidir cuál columna manda: si `valor_reexpresado_pesos / valor_mil_cuotapartes` da cerca de 1, el valor está en pesos.
- **`USB`.** Tercera moneda de la planilla (¿dólar cable?). Sale como `desconocida`, a propósito.

## Falta
- **Cambio de LemonHouse** (otra spec, en `dashboard-inversiones`). Es el flujo de n8n de las 23:30 que llama a `/v1/ultimo` y guarda en `precio`, más la carga única del histórico con `/v1/serie`, el gráfico de evolución y el rendimiento por período. Antes hay que subir al real las migraciones pendientes y darle login a `carga_precios`. La clave `lemonhouse` ya existe y se carga como credencial de n8n.

## Para retomar en esta PC
- `scripts\postgres-local.ps1 levantar`, después `uv run pytest`.
- Al terminar, `scripts\postgres-local.ps1 bajar`.
