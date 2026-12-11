# Статус: dss (форк interuss/dss)

**Обновлено:** 11.12.2026 · **Состояние:** собран и развёрнут в составе UTM на HU

**Площадки:** `HU` — 100.102.109.20 (контейнеры, dev и тяжёлые расчёты, Ubuntu 24.04, 12 vCPU/15 ГБ);
`msk` — 100.100.161.6 (фронт 24/7, nginx, авторизация); `AMS` — 100.113.172.78 (станция управления).

## Где развёрнуто
- **HU**: стек `-p dss_sandbox` (dss + dummy-oauth + cockroachdb), 3 контейнера healthy, unit `utm-dss-sandbox` (Before=utm-core-compose);
- образ `interuss-local/dss:latest`;
- ветка `master` = v0.25.0 + наш патч Keycloak SPKI/aud.

## Что проверено (измерением)
- e2e после обновления: **PASS 32 / FAIL 0**;
- RID v2 пути работают с префиксом `/rid/v2/dss/`.

## Открытые задачи
- при обновлении upstream повторять патч Keycloak (SPKI + aud), он не в upstream.

**Отличие от upstream:** Keycloak-аутентификация с проверкой подписи по SPKI и `aud`, списки `scope` для USS.