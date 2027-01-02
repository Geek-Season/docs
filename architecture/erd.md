# ERD — модель данных

Статус ✅ — таблица **уже есть** в базе (создана миграциями Alembic).
«план» — запланирована на следующие этапы.

| Сущность | Таблица | Что это | Статус |
|---|---|---|---|
| Пользователь | `users` | Ученик (позже — репетитор, админ), вход через Telegram | ✅ |
| Номер ЕГЭ | `exam_numbers` | Позиция в экзамене: «1», …, «19-21», …, «27» | ✅ |
| Задача | `tasks` | Прототип номера: условие, ответ, разбор | ✅ |
| Вопрос задачи | `task_parts` | Вопросы 19, 20, 21 к общему условию игры: у каждого свой ответ и балл | ✅ |
| Файл задачи | `task_files` | Картинка к условию или файл к заданию (xlsx, txt…) | ✅ |
| Попытка | `attempts` | Один ответ ученика на задачу | ✅ |
| Группа | `groups` | Учебная группа репетитора | план |
| Участник группы | `group_members` | Связь ученик ↔ группа | план (служебная) |
| Домашка | `homeworks` | Набор задач банка от админа; без `sent_at` — черновик | ✅ |
| Задача домашки | `homework_tasks` | Задача на своём месте в домашке | ✅ (служебная) |
| Домашка ученика | `homework_assignments` | Кому отправлена домашка и когда он её сдал | ✅ |
| Ответ в домашке | `homework_answers` | Единственная попытка ученика на задачу домашки | ✅ |
| Сессия пробника | `exam_sessions` | Прохождение пробника учеником: срок, баллы | ✅ |
| Ответ в пробнике | `exam_answers` | Позиция варианта: задача, баллы за неё, ответ ученика | ✅ |
| Вариант репетитора | `exam_variants` | Сохранённый вариант, собранный репетитором | план |
| Задача варианта | `variant_tasks` | Связь вариант ↔ задача | план (служебная) |
| Достижение | `achievements` | Справочник: «Первый шаг», «Неделя без пропусков»… | ✅ |
| Полученное достижение | `user_achievements` | Связь ученик ↔ достижение, дата | ✅ (служебная) |
| Уведомление | `notifications` | Сообщение ученику и статус отправки в Telegram | ✅ |

Итого 19 таблиц (**15 уже в базе**), из них **15 — объекты реального мира**.

## Схема

Картинка для презентации: [erd.png](erd.png) (не обновлена для перенумерации 2027; актуальна Mermaid-схема ниже).

```mermaid
erDiagram
    users ||--o{ attempts : "отвечает"
    tasks ||--o{ attempts : "получает ответы"
    exam_numbers ||--o{ tasks : "содержит"
    tasks ||--o{ task_parts : "19, 20, 21"
    tasks ||--o{ task_files : "картинки, файлы"
    task_parts |o--o{ exam_answers : "позиция 19/20/21"

    users ||--o{ groups : "ведёт (репетитор)"
    groups ||--o{ group_members : ""
    users ||--o{ group_members : "состоит"

    users ||--o{ homeworks : "собирает (админ)"
    homeworks ||--o{ homework_tasks : "задачи по порядку"
    tasks ||--o{ homework_tasks : "RESTRICT"
    homeworks ||--o{ homework_assignments : "отправлена"
    users ||--o{ homework_assignments : "получает"
    homework_assignments ||--o{ homework_answers : "одна попытка на задачу"
    tasks ||--o{ homework_answers : ""

    exam_variants ||--o{ variant_tasks : ""
    tasks ||--o{ variant_tasks : ""
    exam_numbers ||--o{ variant_tasks : "позиция"
    users ||--o{ exam_sessions : "проходит"
    exam_variants ||--o{ exam_sessions : ""
    exam_sessions ||--o{ exam_answers : ""
    tasks ||--o{ exam_answers : ""

    achievements ||--o{ user_achievements : ""
    users ||--o{ user_achievements : "получает"
    users ||--o{ notifications : "получает"
    users ||--o{ user_number_ratings : "PTS по номерам"
    exam_numbers ||--o{ user_number_ratings : ""
    users ||--o{ pts_changes : "история PTS"
    attempts ||--o| pts_changes : "первая попытка"
    exam_sessions ||--o{ pts_changes : "задачи пробника"
    users ||--o{ admin_actions : "админ сделал"
    users ||--o{ admin_actions : "с учеником сделали"

    users {
        int id PK
        bigint telegram_id UK "не меняется, даже если сменить @username"
        string first_name
        string last_name "nullable"
        string username "nullable"
        string nickname "nullable; ник на сайте вместо имени"
        string avatar_file "nullable; uploads/avatars"
        bool avatar_custom "своя или фото из Telegram"
        string telegram_photo_uid "nullable; какое фото из Telegram скачано"
        string gender "nullable; m | f"
        float pts "PTS, Glicko-2; старт 1000"
        float pts_rd "уверенность"
        float pts_vol "волатильность"
        int pts_games "засчитано задач"
        string rank_key "nullable; ранг, до входного пробника — null"
        timestamptz calibrated_at "nullable; когда пройден входной пробник"
        string role "student | admin; план: tutor"
        timestamptz blocked_at "nullable; заблокирован админом"
        timestamptz created_at
        timestamptz last_login_at
    }
    exam_numbers {
        int id PK
        string code UK "1 … 19-21 … 27; legacy-23 — архив"
        string title "тема номера"
        boolean is_active "доступен для выбора и прогноза"
        int position UK "порядок карточек"
    }
    tasks {
        int id PK
        int exam_number_id FK
        text statement
        string image_url "nullable"
        string correct_answer "до 255 символов"
        text explanation
        string source "demo | official | approbation | author"
        string source_label "nullable"
        string external_id UK "nullable; id во внешнем банке, например kompege:31499"
        int difficulty "0..100"
        float rating "nullable; рейтинг задачи для PTS, старт 700 + 10 × difficulty"
        float rating_rd "уверенность"
        float rating_vol "волатильность"
        int rating_games "учтено первых попыток"
        bool is_archived "вместо удаления"
        timestamptz created_at
    }
    task_parts {
        int id PK
        int task_id FK "UNIQUE (task_id, number)"
        string number "19 | 20 | 21"
        text question
        string correct_answer "до 255 символов"
        text explanation
    }
    task_files {
        int id PK
        int task_id FK "ON DELETE CASCADE"
        string kind "image | attachment"
        string stored_name UK "случайное имя на диске"
        string original_name "имя для скачивания"
        string content_type
        int size "байт"
        int position "порядок"
        timestamptz created_at
    }
    user_number_ratings {
        int user_id PK "FK"
        int exam_number_id PK "FK"
        float pts "PTS по номеру"
        float rd
        float vol
        int games
    }
    pts_changes {
        int id PK
        int attempt_id FK "nullable, UNIQUE: первая попытка на странице номера"
        int exam_session_id FK "nullable: задача из пробника (пустой ответ = 0)"
        int user_id FK
        int task_id FK
        int exam_number_id FK
        float score "1 | 0 | доля верных частей 19–21; UNIQUE (user_id, task_id)"
        float pts_before
        float pts_after
        float number_pts_before
        float number_pts_after
        float task_before
        float task_after
        timestamptz created_at "время попытки"
    }
    attempts {
        int id PK
        int user_id FK "ON DELETE CASCADE"
        int task_id FK
        string answer "до 255 символов"
        bool is_correct
        timestamptz created_at "индекс"
    }
    groups {
        int id PK
        int tutor_id FK
        string title
        string invite_code UK
    }
    group_members {
        int group_id PK, FK
        int user_id PK, FK
        timestamptz joined_at
    }
    homeworks {
        int id PK
        string title
        text comment "nullable; комментарий ученикам"
        int created_by FK "nullable, ON DELETE SET NULL"
        timestamptz created_at
        timestamptz sent_at "nullable; NULL — черновик"
    }
    homework_tasks {
        int homework_id PK, FK "ON DELETE CASCADE"
        int position PK "1, 2, …"
        int task_id FK "ON DELETE RESTRICT; UNIQUE (homework_id, task_id)"
        varchar(10) number_code "nullable; снимок исходного номера"
        varchar(100) number_title "nullable; снимок исходной темы"
    }
    homework_assignments {
        int id PK
        int homework_id FK "ON DELETE CASCADE; UNIQUE (homework_id, user_id)"
        int user_id FK "ON DELETE CASCADE"
        timestamptz assigned_at
        timestamptz submitted_at "nullable; после сдачи — разборы"
    }
    homework_answers {
        int assignment_id PK, FK "ON DELETE CASCADE"
        int task_id PK, FK "ON DELETE RESTRICT"
        string answer "до 255 символов"
        bool is_correct
        jsonb parts "nullable; ответы 19/20/21 и их верность"
        timestamptz answered_at
    }
    exam_variants {
        int id PK
        int author_id FK
        string title
        int duration_minutes
    }
    variant_tasks {
        int variant_id PK, FK
        int exam_number_id PK, FK
        int task_id FK
    }
    exam_sessions {
        int id PK
        int user_id FK "ON DELETE CASCADE"
        int variant_id FK "план, nullable: вариант репетитора"
        string variant_title "0.17.0, источник готового варианта или NULL"
        timestamptz started_at
        timestamptz deadline_at "источник правды для таймера"
        timestamptz finished_at "nullable"
        int max_score
        int primary_score "nullable до завершения"
    }
    exam_answers {
        int id PK
        int session_id FK "UNIQUE (session_id, position)"
        int position "порядок в варианте"
        int task_id FK
        int part_id FK "nullable: вопрос 19/20/21"
        int points "1 или 2 (номера 26, 27)"
        string answer "nullable; до 255 символов"
        bool is_correct "считается при завершении"
        timestamptz updated_at
        varchar(10) number_code "nullable; снимок исходного номера"
        varchar(100) number_title "nullable; снимок исходной темы"
    }
    achievements {
        string code PK "first_solve, streak_7…"
        string title
        string description
        string icon
        int position
    }
    user_achievements {
        int user_id PK, FK
        string achievement_code PK, FK
        timestamptz received_at
    }
    admin_actions {
        int id PK
        int admin_id FK "nullable; кто сделал"
        int user_id FK "nullable; с кем"
        string action "pts.set | pts.rank | pts.recalibrate | stats.reset | nickname.set | role.grant | user.block | …"
        json details "параметры и было/стало"
        timestamptz created_at
    }
    site_settings {
        string key PK "exam_date"
        string value "nullable"
        timestamptz updated_at
    }
    notifications {
        int id PK
        int user_id FK
        string event_id UK "одно событие — одно уведомление"
        string kind "achievement.granted | exam.finished"
        text text
        timestamptz created_at
        timestamptz sent_at "nullable"
        string error "nullable: почему не ушло"
    }
```

## Ключевые решения

- **Почему `telegram_id`, а не email/пароль.** Пароли не храним — нечему утечь. Telegram подтверждает личность сам.
- **Почему задачи не удаляются, а архивируются (`is_archived`).** На них ссылаются `attempts`: удаление сломало бы историю и статистику ученика.
- **Почему «решено» не хранится отдельной колонкой.** Это вычисляется из `attempts` (есть ли верная попытка). Нет дублирования — нет рассинхронизации.
- **Индекс `(user_id, task_id)` на `attempts`.** Все запросы статистики — «попытки этого ученика»; индекс делает их быстрыми при росте таблицы.
- **`ON DELETE CASCADE` для `attempts.user_id`.** Удаление аккаунта удаляет его попытки (персональные данные).
- **Что лежит в Redis, а не в PostgreSQL.** Временное и «быстрое»: ключи входа по QR и коды (TTL 5 минут), счётчик попыток ввода кода, указатель на идущий пробник (TTL = время до конца), блокировка от двойного старта, рейтинг (sorted set). Всё, что в Redis, можно восстановить из базы: срок пробника — `exam_sessions.deadline_at`, рейтинг — пересчётом из `attempts`.
- **Почему файлы задач на диске, а в базе только описание (`task_files`).** База остаётся лёгкой, файлы отдаются напрямую. Имя на диске случайное: имя от пользователя не попадает в путь, а одинаковые «17.txt» у разных задач не пересекаются. Ученик скачивает файл с исходным именем из `original_name`.
- **Почему 19–21 — отдельная таблица `task_parts`, а не три задачи.** На ЕГЭ это одна игра и три вопроса к ней. Условие хранится один раз в `tasks`, вопросы — в `task_parts`. В пробнике у каждого вопроса своя позиция (`exam_answers.part_id`), поэтому полный вариант — 27 позиций и 29 баллов, а тестовый балл считается точно.
- **Домашка: одна попытка — первичный ключ `homework_answers (assignment_id, task_id)`.** Ответ в домашке — это ещё и обычная строка `attempts` (статистика, PTS), поэтому отдельной связи «попытка ↔ домашка» нет. Строка домашки, попытка и PTS пишутся одним коммитом под блокировкой `homework_assignments` (`SELECT … FOR UPDATE`): двойной клик не начислит PTS дважды. Пропуски после сдачи засчитываются неверными только в счёте домашки — в `attempts` их нет.
- **`homework_tasks.task_id` — `ON DELETE RESTRICT`.** Задачу из домашки нельзя удалить из базы, а в архив можно: архивная задача остаётся в домашке и видна ученику.
- **Подбор пробника (API 0.19.0).** Источник ограничивает выборку по `tasks.source`, уровень определяет приоритет по `tasks.difficulty`. Для случайного входного пробника при пустом `users.rank_key` действует средний уровень. В `exam_answers` сохраняются выбранные задачи. Параметры подбора не требуют новых столбцов.
- **Повторение после пробника (API 0.18.0).** Для неверных и пропущенных позиций `exam_answers` ищем верную попытку в `attempts` по ученику и задаче со временем позже `exam_sessions.finished_at`. Номера 19–21 имеют общий `task_id`. Прогресс вычисляется при чтении, структура таблиц и баллы пробника не меняются.
- **Почему вариант пробника хранится как строки `exam_answers`, без отдельной таблицы вариантов.** Вариант собирается случайно или по одной метке tasks.source_label из действующего банка. Название сохраняется в exam_sessions.variant_title; позиция + задача + ответ — одна строка. Отдельная таблица `exam_variants` понадобится, когда репетитор начнёт собирать варианты вручную.

## Перенумерация демоверсии 2027

Контракт API 0.16.0: `exam_numbers.id` обозначает тему и сохраняется при смене кода.
PTS в `user_number_ratings` и история `pts_changes` остаются связаны с прежними ID тем.
Новый №10 получает новый ID. Графы имеют код `legacy-23`, `is_active=false`;
их задачи — `is_archived=true`. Они остаются в истории и общем PTS, но исключаются
из прогноза и выбора номера.

`exam_answers.number_code/number_title` и `homework_tasks.number_code/number_title` —
nullable-снимки на момент включения задачи. При переносе старых данных их заполняют
до изменения справочника: старые домашки и пробники сохраняют исходные номер и название.
Для 19–21 снимок позиции пробника хранит номер части, тренировочная карточка — `19-21`.
Ссылка для повторения определяется текущей темой задачи; архивные графы такой ссылки не имеют.
Порядок выпуска и проверки: [операционный регламент](../plan/demo-2027-runbook.md).
