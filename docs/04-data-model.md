# 04. Модель данных

Два набора структур: **DTO контракта** (то, что уходит фронту) и **модели CMDBuild-клиента**
(то, что приходит из REST v3). Domain-слой преобразует вторые в первые.

## DTO контракта (наружу, во фронт)

```go
// FilterField — нормализованный дескриптор поля фильтра.
type FilterField struct {
    Name       string        `json:"name"`                 // системное имя атрибута
    Label      string        `json:"label"`                // человекочитаемая подпись
    Type       string        `json:"type"`                 // string|number|boolean|date|lookup|reference|classSelector
    MultiValue bool          `json:"multiValue"`

    // Только для type == "lookup":
    LookupType string        `json:"lookupType,omitempty"`
    Values     []LookupValue `json:"values,omitempty"`

    // Только для type == "reference":
    TargetClass string       `json:"targetClass,omitempty"`

    // Только для ответа /filters/expand:
    Common     *bool         `json:"common,omitempty"`     // есть во всех выбранных классах
    PresentIn  []string      `json:"presentIn,omitempty"`  // в каких классах присутствует
}

// LookupValue — значение справочника.
type LookupValue struct {
    ID          int    `json:"id"`
    Code        string `json:"code"`
    Description string `json:"description"`        // подпись значения
    ParentID    *int   `json:"parentId"`           // для иерархических lookup
}

// ClassOption — вариант в поле-селекторе "Тип CI".
type ClassOption struct {
    Name      string `json:"name"`                 // системное имя дочернего класса
    Label     string `json:"label"`
    HasStatus bool   `json:"hasStatus"`            // есть ли статус-атрибут
}

// RootSchema — ответ GET /filters/root.
type RootSchema struct {
    Class       string         `json:"class"`
    Fields      []FilterField  `json:"fields"`
    CITypeField ClassSelector  `json:"ciTypeField"`
}

// ClassSelector — синтетическое поле "Тип CI".
type ClassSelector struct {
    Name       string        `json:"name"`          // "__ciType"
    Label      string        `json:"label"`
    Type       string        `json:"type"`          // "classSelector"
    MultiValue bool          `json:"multiValue"`
    Values     []ClassOption `json:"values"`
}

// ExpandRequest — тело POST /filters/expand.
type ExpandRequest struct {
    Classes  []string                 `json:"classes"`            // >=1
    Selected map[string][]interface{} `json:"selected,omitempty"` // имя поля -> выбранные значения
}

// ExpandResponse — ответ POST /filters/expand.
type ExpandResponse struct {
    Classes []string      `json:"classes"`
    Fields  []FilterField `json:"fields"`
}

// APIError — единый формат ошибки.
type APIError struct {
    Error struct {
        Code    string                 `json:"code"`
        Message string                 `json:"message"`
        Details map[string]interface{} `json:"details,omitempty"`
    } `json:"error"`
}
```

## Модели CMDBuild-клиента (внутрь, из REST v3)

Это упрощённые проекции ответов CMDBuild — только поля, которые реально используем.

```go
// cmdbClass — элемент GET /classes.
type cmdbClass struct {
    Name        string `json:"name"`
    Description string `json:"description"`
    Parent      string `json:"parent"`      // имя класса-родителя ("" у корня)
    Prototype   bool   `json:"prototype"`   // true у суперклассов (абстрактных)
}

// cmdbAttribute — элемент GET /classes/{id}/attributes.
type cmdbAttribute struct {
    Name        string `json:"name"`
    Description string `json:"description"`
    Type        string `json:"type"`         // string|integer|decimal|boolean|date|lookup|reference|foreignkey|...
    Active      bool   `json:"active"`
    Mode        string `json:"mode"`         // read|write|hidden
    LookupType  string `json:"lookupType"`   // для type == lookup
    TargetClass string `json:"targetClass"`  // для reference/foreignkey (или выводится из domain)
    Domain      string `json:"domain"`       // для reference
    Index       int    `json:"index"`        // порядок отображения
}

// cmdbLookupValue — элемент GET /lookup_types/{type}/values.
type cmdbLookupValue struct {
    Id          int    `json:"_id"`
    Code        string `json:"code"`
    Description string `json:"description"`
    ParentId    *int   `json:"parentId"`
    Active      bool   `json:"active"`
    Number      int    `json:"number"`       // порядок сортировки
}

// cmdbSession — ответ POST /sessions.
type cmdbSession struct {
    Id string `json:"_id"`                    // токен сессии
}
```

> Точные имена полей REST v3 подтверждаются на этапе реализации против конкретного инстанса
> (см. [05](05-cmdbuild-integration.md)); клиент изолирует эти детали от контракта.

## Правила преобразования (domain)

1. **Тип:** `cmdbAttribute.Type` → `FilterField.Type` по таблице маппинга из [03](03-api-contract.md).
2. **Label:** `cmdbAttribute.Description` (или перевод) → `FilterField.Label`; при пустом — fallback на `Name`.
3. **lookup:** заполняем `LookupType` и подгружаем `Values` (только `Active`, отсортированные по `Number`).
4. **reference/foreignkey:** заполняем `TargetClass`; если пусто — выводим из `Domain`. `Values` не заполняем.
5. **Фильтрация:** отбрасываем `Active == false`, `Mode == "hidden"`, служебные имена (список в конфиге).
6. **Порядок полей:** по `cmdbAttribute.Index`, затем по `Name`.

## Разрешение конфликта типов при merge (expand)

Если один и тот же `name` в разных классах имеет **разные** нормализованные типы:
- берётся тип из класса, идущего первым в `classes` запроса (детерминированно);
- инцидент логируется на уровне `warn` с указанием классов и типов;
- поле остаётся одним элементом `fields[]`, `presentIn` включает все классы, где имя встречается.

Это редкий случай (обычно унаследованные атрибуты одинаковы), но правило зафиксировано во избежание
недетерминированного поведения.
