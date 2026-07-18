# 09. Кросс-срезы

## Конфигурация (env)

| Переменная | Назначение | Пример / дефолт |
|------------|-----------|-----------------|
| `HTTP_ADDR` | адрес сервиса | `:8080` |
| `CMDBUILD_BASE_URL` | базовый URL CMDBuild | `https://cmdb.example.com/cmdbuild` |
| `CMDBUILD_USERNAME` | логин сервис-аккаунта | — (secret) |
| `CMDBUILD_PASSWORD` | пароль сервис-аккаунта | — (secret) |
| `CMDBUILD_TIMEOUT` | таймаут запросов к CMDBuild | `10s` |
| `ROOT_CLASS` | корневой класс CI | `Ci` |
| `STATUS_ATTRIBUTE_NAME` | имя статус-атрибута | `Status` |
| `SYSTEM_ATTRIBUTES` | исключаемые служебные атрибуты | `Id,IdClass,User,BeginDate,EndDate` |
| `CHILD_CLASSES_RECURSIVE` | всё поддерево vs прямые потомки | `false` |
| `EXPAND_INCLUDE_INHERITED` | включать унаследованные от корня в expand | `false` |
| `REDIS_ADDR` | адрес Redis | `localhost:6379` |
| `REDIS_PASSWORD` / `REDIS_DB` | параметры Redis | — / `0` |
| `CACHE_TTL_CLASSES` / `CACHE_TTL_ATTRS` / `CACHE_TTL_LOOKUP` / `CACHE_TTL_SCHEMA` | TTL кэша | `1h/1h/6h/1h` |
| `CACHE_TTL_SESSION` | TTL токена сессии | `25m` |
| `WARMUP_ON_START` | прогрев корневой схемы | `false` |
| `ADMIN_TOKEN` | токен для `/cache/invalidate` | — (secret) |
| `LOG_LEVEL` | уровень логов | `info` |
| `LOCALE` | язык меток из CMDBuild | `ru` |

Секреты (`*_PASSWORD`, `ADMIN_TOKEN`) — только через env/secret-менеджер, не в репозитории, не в логах.

## Формат ошибок

Единый JSON (см. [03](03-api-contract.md)):
```json
{ "error": { "code": "CMDBUILD_UNAVAILABLE", "message": "CMDBuild временно недоступен", "details": {} } }
```
- Наружу — безопасные сообщения без внутренних деталей CMDBuild/стектрейсов.
- Внутренние подробности (тело ответа CMDBuild, статус) — только в лог с `request_id`.

## Логирование

- Структурные логи (JSON), поля: `ts`, `level`, `request_id`, `method`, `path`, `status`, `latency_ms`,
  `cache` (`hit`/`miss`), `cmdb_calls`, `error`.
- `request_id` генерируется middleware и прокидывается в вызовы CMDBuild-клиента.
- Секреты и токены никогда не логируются.

## Метрики (Prometheus-совместимо)

| Метрика | Тип | Назначение |
|---------|-----|-----------|
| `http_request_duration_seconds{route}` | histogram | латентность эндпоинтов |
| `cache_requests_total{result="hit\|miss"}` | counter | hit ratio кэша |
| `cmdbuild_requests_total{endpoint,status}` | counter | обращения к CMDBuild |
| `cmdbuild_request_duration_seconds` | histogram | латентность CMDBuild |
| `cmdbuild_reauth_total` | counter | число переаутентификаций |

Экспорт на `/metrics`. Health: `/healthz` (жив), `/readyz` (готов — проверка Redis/CMDBuild опционально).

## Локализация меток

- `label` берётся из перевода CMDBuild под `LOCALE`, при отсутствии — из `description`, затем fallback на `name`.
- Если CMDBuild v3 отдаёт переводы отдельным ресурсом/полем — клиент подтягивает их вместе с атрибутами
  (уточняется на M2). Значения lookup локализуются аналогично (`description`).

## Безопасность

- **Креды CMDBuild и admin-токен** — только env/secret; в логи и ответы не попадают.
- **Публичные эндпоинты** (`/filters/*`) — только чтение метаданных; при необходимости за ними ставится
  общий шлюз/аутентификация фронта (вне scope сервиса).
- **Admin-эндпоинт** (`/cache/invalidate`) — защищён `ADMIN_TOKEN` (заголовок), рекомендуется также сетевое
  ограничение (internal-only). Варианты усиления: mTLS / доступ только из внутренней сети.
- **CORS** — разрешённые origin фронта настраиваются в конфиге.
- **TLS** — терминируется на шлюзе/ingress; наружу только HTTPS.

## Деплой

- Артефакт — Docker-образ (multi-stage build, distroless/alpine).
- Зависимости рантайма: доступность CMDBuild и Redis.
- Горизонтальное масштабирование — сервис stateless, состояние только в Redis (кэш) → можно несколько реплик.
- Конфиг — через env/secret; манифесты (k8s Deployment/Service или compose) — на M8.
- Readiness/liveness пробы на `/readyz` / `/healthz`.

## Наблюдаемость деградаций

| Симптом | Вероятная причина | Диагностика |
|---------|-------------------|-------------|
| Рост латентности `/filters/*` | низкий cache hit ratio / медленный CMDBuild | `cache_requests_total`, `cmdbuild_request_duration_seconds` |
| Всплеск `cmdbuild_reauth_total` | короткий TTL сессии / инвалидация токена | сверить `CACHE_TTL_SESSION` с таймаутом CMDBuild |
| `502 CMDBUILD_UNAVAILABLE` | CMDBuild недоступен/таймаут | логи с `request_id`, статус CMDBuild |
| Устаревшая схема фильтров | модель изменилась, кэш не сброшен | `POST /cache/invalidate {scope:"all"}` |
