# Архитектурные диаграммы

Диаграммы описывают решение из [задачи](issue.md). Исходники приведены в Mermaid и остаются редактируемыми.

## C2. Контейнеры

```mermaid
flowchart LR
    User[Покупатель]

    subgraph Untrusted[Недоверенная клиентская среда]
        Web[Браузер и frontend]
    end

    subgraph Trusted[Доверенная серверная среда магазина]
        API[Backend магазина]
        DB[(База данных)]
        Audit[(Журнал аудита)]
    end

    User -->|Выбор оценки и ввод текста| Web
    Web -->|HTTPS / JSON: сессия, productId или reviewId, rating, text| API
    API -->|HTTPS / JSON: отзыв либо код ошибки| Web
    API <-->|SQL в транзакции: отзывы и агрегированный рейтинг| DB
    API -->|Структурированные события: requestId, actorId, objectId, результат| Audit
```

Граница доверия проходит между браузером и backend. Frontend улучшает ввод, но backend не доверяет переданным `rating`, идентификаторам и сведениям о пользователе. База данных принимает запись только от backend и дополнительно ограничивает диапазон оценки.

## C3. Компоненты backend

```mermaid
flowchart TB
    Web[Frontend]

    subgraph Backend[Backend магазина]
        Controller[Review API Controller]
        Auth[Session Authentication]
        Access[Review Access Policy]
        Validator[Rating Validator: integer 1..5]
        Service[Review Service]
        Rating[Rating Aggregator]
        Repo[Review Repository]
        Errors[API Error Mapper]
        AuditPublisher[Audit Publisher]
    end

    DB[(БД: CHECK rating 1..5)]
    Audit[(Журнал аудита)]

    Web -->|HTTPS / JSON| Controller
    Controller -->|Корректный DTO| Auth
    Auth -->|Сессия подтверждена| Access
    Access -->|Операция разрешена| Validator
    Validator -->|rating допустим или отсутствует в PATCH| Service
    Service --> Repo
    Service -->|Пересчёт рейтинга| Rating
    Rating --> Repo
    Repo <-->|SQL: одна транзакция| DB

    Controller -.->|400| Errors
    Auth -.->|401| Errors
    Access -.->|403 / 404 / 409| Errors
    Validator -.->|422 INVALID_RATING| Errors
    Repo -.->|503| Errors
    Service -->|Успешная операция| AuditPublisher
    Errors -->|Отказ или ошибка| AuditPublisher
    AuditPublisher -->|Без текста отзыва и токенов| Audit
    Service -->|201 / 200| Controller
    Errors -->|Без изменения данных| Controller
    Controller -->|HTTPS / JSON| Web
```

`Rating Validator` используется всеми операциями записи. `Review Repository` сохраняет отзыв и хранимый агрегат в одной транзакции; ограничение БД остаётся последним уровнем защиты.

## Последовательность As Is

Диаграмма показывает текущее проблемное поведение, при котором оценка `50` проходит от интерфейса до базы данных и отображается пользователю.

```mermaid
sequenceDiagram
    actor User as Покупатель
    participant Web as Frontend
    participant API as Backend
    participant DB as БД

    User->>Web: Вводит отзыв и оценку 50
    Web->>API: POST review, rating=50
    Note over Web,API: Ограничение браузера обойдено
    API->>API: Проверяет запрос без диапазона rating
    Note over API,DB: Сервер и БД не обеспечивают правило 1..5
    API->>DB: INSERT review, возможно UPDATE rating
    DB-->>API: Запись подтверждена
    API-->>Web: 201, отзыв с rating=50
    Web-->>User: Показывает 50/5
```

## Последовательность To Be

```mermaid
sequenceDiagram
    actor User as Покупатель
    participant Web as Frontend
    participant API as Backend
    participant DB as БД
    participant Audit as Журнал аудита

    User->>Web: Создаёт или изменяет отзыв
    Web->>API: HTTPS JSON: session, id, rating, text
    API->>API: Разбирает JSON, проверяет сессию, права и состояние

    alt Нет сессии, прав или доступного объекта
        API->>Audit: Отказ: requestId, actorId, objectId, код
        API-->>Web: 401 / 403 / 404 / 409
        Web-->>User: Показывает причину отказа
    else Базовые проверки пройдены
        API->>API: Проверяет integer rating в диапазоне 1..5

        alt rating недопустим
            API->>Audit: INVALID_RATING без текста отзыва
            API-->>Web: 422 INVALID_RATING
            Web-->>User: Показывает ошибку и сохраняет текст формы
        else rating допустим
            API->>DB: BEGIN и INSERT или UPDATE review
            API->>DB: UPDATE агрегированного рейтинга
            API->>DB: COMMIT

            alt Транзакция подтверждена
                DB-->>API: Успех
                API->>Audit: Создание или изменение успешно
                API-->>Web: 201 Created / 200 OK
                Web-->>User: Показывает сохранённый отзыв
            else Ошибка или результат записи не подтверждён
                DB-->>API: Ошибка
                API->>DB: ROLLBACK, если транзакция активна
                API->>Audit: REVIEW_WRITE_UNAVAILABLE
                API-->>Web: 503, публикация не подтверждена
                Web-->>User: Показывает временную ошибку
            end
        end
    end
```

В ветке отказа запись отсутствует. В успешной ветке отзыв и хранимый рейтинг меняются атомарно. Прямой вызов API проходит ту же проверку, а `CHECK` БД блокирует недопустимое значение даже при ошибке приложения.
