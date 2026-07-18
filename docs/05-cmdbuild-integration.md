# 05. Интеграция с CMDBuild REST API v3

Базовый URL: `{CMDBUILD_BASE_URL}/services/rest/v3` (например `https://cmdb.example.com/cmdbuild/services/rest/v3`).
Все запросы — под техническим сервис-аккаунтом.

> Точные пути/поля REST v3 варьируются между версиями CMDBuild. Ниже — целевой контракт клиента;
> при реализации сверяем против конкретного инстанса и правим только слой клиента (контракт с фронтом стабилен).

## Аутентификация и сессия

```mermaid
sequenceDiagram
    participant SVC as Сервис (client)
    participant RDS as Redis
    participant CMDB as CMDBuild v3

    SVC->>RDS: GET cmdb:session
    alt токен есть
        RDS-->>SVC: token
    else токена нет
        SVC->>CMDB: POST /sessions {username, password}
        CMDB-->>SVC: 200 { "_id": "<token>" }
        SVC->>RDS: SET cmdb:session token (TTL < session timeout)
    end
    SVC->>CMDB: GET ... (Header: CMDBuild-Authorization: token)
    alt 401 Unauthorized
        SVC->>CMDB: POST /sessions (переаутентификация)
        CMDB-->>SVC: новый token
        SVC->>RDS: SET cmdb:session
        SVC->>CMDB: повтор исходного запроса (1 раз)
    end
```

- **Логин:** `POST /sessions` с телом `{ "username": "...", "password": "..." }` → `{ "_id": "<token>" }`.
- **Использование:** заголовок `CMDBuild-Authorization: <token>` в каждом запросе.
- **Хранение:** токен кэшируется в Redis (`cmdb:session`) с TTL меньше таймаута сессии CMDBuild.
- **Обновление:** при `401` — одна переаутентификация и один повтор исходного запроса; при повторной неудаче — ошибка `CMDBUILD_UNAVAILABLE`.
- **Конкурентность:** переаутентификация защищена singleflight (один логин на всех).

## Используемые эндпоинты

| Назначение | Метод/путь | Используем |
|------------|-----------|-----------|
| Логин | `POST /sessions` | получить токен |
| Список классов | `GET /classes` | иерархия: `name`, `parent`, `prototype`, `description` |
| Атрибуты класса | `GET /classes/{className}/attributes` | `name`, `type`, `description`, `active`, `mode`, `lookupType`, `targetClass`/`domain`, `index` |
| Значения lookup | `GET /lookup_types/{lookupType}/values` | `_id`, `code`, `description`, `parentId`, `active`, `number` |

Пагинация (если применимо у инстанса) — параметры `limit`/`start`; клиент вычитывает все страницы для метаданных.

## Определение дочерних классов

Дочерние классы корневого класса `root` = классы из `GET /classes`, у которых `parent == root`.

- **По умолчанию — только прямые потомки** (`parent == root`).
- Флаг конфига `childClassesRecursive` (дефолт `false`) включает рекурсивный обход всего поддерева
  (потомки потомков), если модель предполагает многоуровневую иерархию под корнем.
- Абстрактные суперклассы (`prototype == true`) в списке «Тип CI» **можно** оставлять как выбираемые
  (управляется флагом `includePrototypesAsCIType`, дефолт `false` — обычно выбирают конкретные классы).

## Определение `hasStatus`

`hasStatus` для класса = среди его атрибутов есть активный атрибут с именем = `STATUS_ATTRIBUTE_NAME`
(конфиг, дефолт `Status`). Тип статус-атрибута обычно `lookup`.

## Обработка ошибок CMDBuild

| Ситуация | Реакция клиента |
|----------|-----------------|
| `401` | переаутентификация + 1 повтор; затем `CMDBUILD_UNAVAILABLE` |
| `404` на классе/lookup | `INVALID_CLASS` / пустой набор значений (в зависимости от контекста) |
| `5xx`, таймаут, сетевые ошибки | `CMDBUILD_UNAVAILABLE` (502 наружу), лог + метрика |
| Некорректный JSON | `INTERNAL`, лог |

Таймауты и повторы (кроме 401-reauth) — настраиваются в конфиге; идемпотентные `GET` можно повторять
с экспоненциальной задержкой (дефолт — без ретраев на 5xx в первой версии, только лог).

## Что кэшируется на стороне клиента/сервиса

Все перечисленные метаданные кэшируются в Redis (см. [06. Кэширование](06-caching.md)):
сессия, список классов, атрибуты по классу, значения по lookup-типу, а также собранные схемы `root`/`expand`.
