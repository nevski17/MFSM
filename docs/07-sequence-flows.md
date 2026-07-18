# 07. Потоки (sequence-диаграммы)

## Поток 1 — Первичный запрос (`GET /filters/root`)

```mermaid
sequenceDiagram
    participant FE as Фронтенд
    participant H as Gin handler
    participant D as SchemaBuilder
    participant C as Redis cache
    participant CL as CMDBuild client
    participant CMDB as CMDBuild v3

    FE->>H: GET /api/v1/filters/root
    H->>D: BuildRootSchema(root)
    D->>C: GET cmdb:schema:root:{root}
    alt схема в кэше
        C-->>D: RootSchema
    else промах
        D->>C: GET cmdb:class:{root}:attrs
        alt промах атрибутов
            D->>CL: GetAttributes(root)
            CL->>CMDB: GET /classes/{root}/attributes
            CMDB-->>CL: attributes
            CL-->>D: attributes
            D->>C: SET cmdb:class:{root}:attrs
        end
        loop по каждому lookup-атрибуту
            D->>C: GET cmdb:lookup:{type}
            alt промах
                D->>CL: GetLookupValues(type)
                CL->>CMDB: GET /lookup_types/{type}/values
                CMDB-->>CL: values
                D->>C: SET cmdb:lookup:{type}
            end
        end
        D->>CL: GetClasses() (для дочерних классов + hasStatus)
        CL->>CMDB: GET /classes
        CMDB-->>CL: classes
        Note over D: маппинг типов, фильтрация,<br/>сборка fields[] + ciTypeField
        D->>C: SET cmdb:schema:root:{root}
    end
    D-->>H: RootSchema
    H-->>FE: 200 JSON (fields[], ciTypeField)
```

Фронт по ответу рисует поля: lookup — сразу со значениями, reference — как выбор по имени класса,
`ciTypeField` — мультиселект дочерних классов.

## Поток 2 — Расширение по дочерним классам (`POST /filters/expand`)

```mermaid
sequenceDiagram
    participant FE as Фронтенд
    participant H as Gin handler
    participant D as SchemaBuilder
    participant C as Redis cache
    participant CL as CMDBuild client
    participant CMDB as CMDBuild v3

    FE->>H: POST /api/v1/filters/expand {classes, selected}
    H->>H: валидация тела (classes >= 1)
    H->>D: BuildExpandSchema(classes, selected)
    D->>C: GET cmdb:schema:expand:{sha1(sortedClasses)}
    alt схема в кэше
        C-->>D: ExpandResponse
    else промах
        loop по каждому классу из classes
            D->>C: GET cmdb:class:{name}:attrs
            alt промах
                D->>CL: GetAttributes(name)
                CL->>CMDB: GET /classes/{name}/attributes
                CMDB-->>CL: attributes
                D->>C: SET cmdb:class:{name}:attrs
            end
        end
        Note over D: merge по имени атрибута:<br/>presentIn[], common = во всех классах,<br/>исключить унаследованные от корня (по флагу)
        loop по каждому lookup-атрибуту (вкл. Status)
            D->>C: GET/SET cmdb:lookup:{type}
        end
        D->>C: SET cmdb:schema:expand:{hash}
    end
    D-->>H: ExpandResponse
    H-->>FE: 200 JSON (fields[] с common/presentIn)
```

Фронт дорисовывает форму: общие поля (`common: true`) — в общей секции, специфичные — с пометкой класса;
статус-поле присутствует, только если хотя бы один выбранный класс имеет `Status`.

## Поток 3 — Обработка ошибок и переаутентификация

```mermaid
sequenceDiagram
    participant D as SchemaBuilder
    participant CL as CMDBuild client
    participant CMDB as CMDBuild v3
    participant H as Gin handler
    participant FE as Фронтенд

    D->>CL: GetAttributes(name)
    CL->>CMDB: GET /classes/{name}/attributes
    alt 401 Unauthorized
        CL->>CMDB: POST /sessions (reauth, singleflight)
        CMDB-->>CL: новый токен
        CL->>CMDB: повтор запроса (1 раз)
        CMDB-->>CL: attributes
    else 404 (нет класса)
        CMDB-->>CL: 404
        CL-->>D: ErrNotFound
        D-->>H: INVALID_CLASS
        H-->>FE: 400 { error }
    else 5xx / timeout
        CMDB-->>CL: 5xx / timeout
        CL-->>D: ErrUnavailable
        D-->>H: CMDBUILD_UNAVAILABLE
        H-->>FE: 502 { error }
    end
```

## Поток 4 — Инвалидация кэша (admin)

```mermaid
sequenceDiagram
    participant OP as Оператор/CI
    participant H as Gin handler (admin)
    participant C as Redis cache

    OP->>H: POST /api/v1/cache/invalidate {scope, name}
    H->>H: проверка admin-токена
    alt scope = all
        H->>C: SCAN + DEL cmdb:* (кроме session)
    else scope = class
        H->>C: DEL cmdb:class:{name}:attrs
        H->>C: SCAN + DEL cmdb:schema:*
    else scope = lookup
        H->>C: DEL cmdb:lookup:{name}
        H->>C: SCAN + DEL cmdb:schema:*
    end
    H-->>OP: 200 { invalidated: N }
```
