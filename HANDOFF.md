# Handoff. Dónde quedó cuotapartes-ar

Última sesión: 2026-12-03.

## Hecho
- Spec (`docs/specs/2026-11-19-cuotapartes-ar.md`) y plan (`docs/plans/2026-11-19-cuotapartes-ar.md`) aprobados. C5 pasó a P2.
- Tareas T1 a T10 y T12, una por commit. Son 60 tests, la CI está en verde (tests e imagen de Docker) y hubo una prueba local con curl contra datos inventados.
- **T11, el despliegue en la VM** (2026-11-24). Servicio `cuotapartes` en `~/stack` vía `docker-compose.override.yml`, `healthy` y sin puertos publicados. `/salud`, `/v1/ultimo` y `/v1/estado` responden desde `stack-n8n-1`. El valor de IOLDOLAR que devuelve `/v1/ultimo` coincide al sexto decimal con el que publica el banco. `docs/operar.md` quedó corregida con lo que se hizo de verdad: el `.env` armado sin que las claves pasen por pantalla, el override del compose y cómo mirar la base.

- **Cambio `vista-actual-por-fecha`** (T1 a T3 en el repo). La vista ordena por fecha en `db/esquema.sql` y en la base real. Comprobado el 2026-12-03 en la VM: `pg_get_viewdef` con el orden nuevo, 0 clases con fecha vieja (antes eran unas 3.806), y `ingesta` y `api_lectura` siguen leyendo la vista. La ingesta de las 23:00 corrió sin cortes del 26/11 al 02/12, con 4.320 a 4.334 filas por captura y 3.954 a 3.974 versiones nuevas por noche, igual que antes del cambio (3.946 a 3.975). Señal de éxito 2 cumplida. Aviso de `docs/operar.md` sacado.

## Abierto
- **Moneda, decidida el 2026-12-03 sin cambiar código.** El servicio usa `moneda`. Los fondos que usa LemonHouse (ARS y USD) traen la misma moneda en `moneda` y en `moneda_fondo`. Sin resolver: 341 clases donde las dos columnas difieren (222 USD/ARS, 45 ARS/USD, 38 USB/USD, 27 USD/USB, 6 USB/ARS y 3 ARS/USB). Si LemonHouse suma un fondo de esas clases, se reabre. Hoy no hay guarda automática que lo detecte: solo el chequeo manual de `docs/operar.md`. La guarda de verdad es devolver `desconocida` cuando difieren (hallazgo importante del `/code-review`, pendiente, necesita su spec y plan). Para decidir cuál columna manda, comparar `valor_reexpresado_pesos / valor_mil_cuotapartes` con el dólar del día: cerca de 1 es que el valor está en pesos.
- **`USB`.** Es una tercera moneda de la planilla (¿dólar cable?). Hoy sale como `desconocida`, a propósito.

## Falta, en orden
1. **`/code-review`.** Es el paso 8 de `verify-after-changes`, que ya corrió el 2026-12-03: 65 tests, ruff limpio, 6 pedidos reales contra datos inventados y C16 a C19 fusionados en la spec principal.
2. **Cambio de LemonHouse** (otra spec, en `dashboard-inversiones`). Es el flujo de n8n de las 23:30 que llama a `/v1/ultimo` y guarda en `precio`, más la carga única del histórico con `/v1/serie`, el gráfico de evolución y el rendimiento por período. Antes hay que subir al real las migraciones pendientes y darle login a `carga_precios`. La clave `lemonhouse` ya existe y se carga como credencial de n8n.

## Para retomar en esta PC
- `scripts\postgres-local.ps1 levantar`, después `uv run pytest`.
- Al terminar, `scripts\postgres-local.ps1 bajar`.
