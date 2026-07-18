# 03. API-контракт

Базовый префикс: `/api/v1`. Формат — JSON. Формальная спецификация: [`api/openapi.yaml`](../api/openapi.yaml).
Примеры ниже согласованы со схемами OpenAPI.

## Общие правила

- Все имена полей и классов — **системные имена CMDBuild** (`name`), человекочитаемые подписи — в `label`
  (из `description`/перевода CMDBuild, см. [09](09-cross-cutting.md)).
- `type` — нормализованный тип поля контракта (не «сырой» тип CMDBuild), см. таблицу маппинга ниже.
- `multiValue: true` означает, что фронт может выбрать несколько значений (мультиселект).
- Ошибки — единый формат (см. раздел «Ошибки»).

## Нормализованные типы полей (`type`)

| `type` | Как рисует фронт | Доп. поля в дескрипторе |
|--------|------------------|-------------------------|
| `string` | текстовый ввод | — |
| `number` | числовой ввод / диапазон | — |
| `boolean` | да/нет | — |
| `date` | дата / диапазон дат | — |
| `lookup` | выпадающий список сразу со значениями | `lookupType`, `values[]` |
| `reference` | выбор по имени класса (значения фронт грузит сам, вне scope) | `targetClass` |
| `classSelector` | мультиселект «Тип CI» | `values[]` (список `ClassOption`) |

### Маппинг «сырых» типов CMDBuild → `type`

| Тип атрибута CMDBuild | `type` контракта | Примечание |
|-----------------------|------------------|------------|
| `string`, `text`, `char`, `ipaddress` | `string` | |
| `integer`, `decimal`, `double`, `foreignId` | `number` | |
| `boolean` | `boolean` | |
| `date`, `time`, `timestamp` | `date` | |
| `lookup` | `lookup` | добавляем `lookupType` + `values[]` |
| `reference`, `foreignkey` | `reference` | добавляем `targetClass`, значения НЕ отдаём |

### Фильтрация атрибутов (какие попадают в схему)

Включаем атрибут, если он одновременно:
- `active == true`;
- `mode != "hidden"` (скрытые в UI не отдаём);
- не системный служебный (`Id`, `IdClass`, `User`, `BeginDate`, `EndDate` и т.п. — список в конфиге).

---

## Эндпоинт 1 — `GET /api/v1/filters/root`

Возвращает схему фильтров корневого класса CI.

**Query-параметры:**
- `class` (опционально) — имя класса. По умолчанию берётся корневой класс из конфига сервиса.

**Ответ `200`:**
```json
{
  "class": "Ci",
  "fields": [
    { "name": "Description", "label": "Описание", "type": "string", "multiValue": false },
    {
      "name": "Brand", "label": "Производитель", "type": "lookup",
      "lookupType": "Brands", "multiValue": true,
      "values": [
        { "id": 1, "code": "HP",   "description": "Hewlett-Packard", "parentId": null },
        { "id": 2, "code": "DELL", "description": "Dell",            "parentId": null }
      ]
    },
    {
      "name": "Room", "label": "Помещение", "type": "reference",
      "targetClass": "Room", "multiValue": true
    }
  ],
  "ciTypeField": {
    "name": "__ciType", "label": "Тип CI", "type": "classSelector", "multiValue": true,
    "values": [
      { "name": "Server",      "label": "Сервер", "hasStatus": true },
      { "name": "Workstation", "label": "АРМ",    "hasStatus": false }
    ]
  }
}
```

Пояснения:
- `fields[]` — атрибуты корневого класса, прошедшие фильтрацию, с обогащением lookup.
- `ciTypeField` — синтетическое поле (`name: "__ciType"`), его `values` — дочерние классы корня.
  `hasStatus` показывает, есть ли у класса статус-атрибут (имя настраивается, дефолт `Status`).

---

## Эндпоинт 2 — `POST /api/v1/filters/expand`

Принимает выбранные дочерние классы (+ уже выбранные значения) и возвращает объединённую схему их атрибутов.

**Тело запроса:**
```json
{
  "classes": ["Server", "NetworkDevice"],
  "selected": {
    "Brand": [1, 2],
    "__status": ["active"]
  }
}
```
- `classes` (обязательно, ≥1) — системные имена выбранных дочерних классов.
- `selected` (опционально) — карта «имя поля → выбранные значения». Передаётся для контекста/будущей
  зависимой фильтрации; в первой версии сервис её валидирует, но объём атрибутов от неё не зависит.

**Ответ `200`:**
```json
{
  "classes": ["Server", "NetworkDevice"],
  "fields": [
    {
      "name": "SerialNumber", "label": "Серийный номер", "type": "string",
      "multiValue": false, "common": true, "presentIn": ["Server", "NetworkDevice"]
    },
    {
      "name": "CPU", "label": "Процессор", "type": "string",
      "multiValue": false, "common": false, "presentIn": ["Server"]
    },
    {
      "name": "Status", "label": "Статус", "type": "lookup", "lookupType": "State",
      "multiValue": true, "common": false, "presentIn": ["Server"],
      "values": [
        { "id": 1, "code": "active",  "description": "Активен",  "parentId": null },
        { "id": 2, "code": "retired", "description": "Списан",   "parentId": null }
      ]
    }
  ]
}
```

Пояснения к merge-логике:
- Атрибуты всех выбранных классов объединяются по **имени** (`name`).
- `presentIn` — список классов, в которых атрибут присутствует.
- `common == true`, если `presentIn` содержит **все** классы из запроса (иначе — специфичный).
- При совпадении имени, но конфликте типов между классами — атрибут помечается и логируется;
  правило разрешения конфликта задокументировано в [04. Модель данных](04-data-model.md).
- Атрибуты, унаследованные от корня и уже показанные на шаге 1, по умолчанию исключаются из expand
  (управляется флагом конфига `expandIncludeInherited`, дефолт `false`), чтобы не дублировать поля на форме.
- **Статус** — обычный lookup-атрибут; присутствует не у всех классов → виден через `presentIn`.

---

## Ошибки (единый формат)

```json
{ "error": { "code": "INVALID_CLASS", "message": "Класс 'Foo' не найден", "details": {} } }
```

| HTTP | `code` | Когда |
|------|--------|-------|
| 400 | `INVALID_REQUEST` | некорректное тело/параметры |
| 400 | `INVALID_CLASS` | запрошен несуществующий класс |
| 401 | `UNAUTHORIZED` | админ-эндпоинт без валидного токена |
| 502 | `CMDBUILD_UNAVAILABLE` | CMDBuild недоступен/таймаут/5xx |
| 500 | `INTERNAL` | прочие ошибки |

## Версионирование

Версия в URL (`/api/v1`). Обратно несовместимые изменения контракта → `/api/v2`.
Добавление необязательных полей — не ломающее изменение в рамках `v1`.
