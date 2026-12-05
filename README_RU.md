<a id="overview"></a>

# TLT TG Aggregator Manager

[English](README_ENG.MD) · [Русский](README_RU.md) · [English (PDF)](README_ENG.PDF) · [Русский (PDF)](README.PDF)

Сервис подключает аккаунты и ботов к Telegram. Веб-приложение через HTTP получает диалоги и отправляет сообщения, а внешний агрегатор получает события через вебхук.

### Сервисы и направления обмена

```mermaid
flowchart LR
    W["Веб-приложение"] -->|HTTP API| M["TLT Manager · FastAPI и Telethon"]
    T["Telegram"] <-->|MTProto| M
    M -->|JSON-вебхук| A["Внешний агрегатор"]
    M <-->|SQL| P[("PostgreSQL")]
    M <-->|S3 API| S[("S3 / MinIO")]
    M <-->|Файлы| D["Локальный диск"]
```

FastAPI и клиенты Telethon работают в одном процессе asyncio. Поэтому HTTP-запрос может обратиться к уже открытой сессии Telegram. Настройки для следующего запуска менеджер читает из PostgreSQL.

### Как пользоваться руководством

- [Структура проекта](#structure)
- [Запуск и подключение клиента](#start)
- [От события Telegram до вебхука](#events)
- [Диалоги, папки и архив](#dialogs)
- [Подключения и хранение](#storage)
- [Проверка одного диалога](#guide)
- [Справочник HTTP API](#api)
- [Диагностика и проверка](#runbook)

> **Пример сквозного сценария.** Собеседник прислал фото. В живом диалоге веб-клиент увидит новое сообщение. Агрегатор получит JSON-вебхук, а по бакету и ключу из события можно запросить временную ссылку на сохранённое фото.

<a id="structure"></a>

## Структура проекта

Входная точка собирает приложение. HTTP-контракты, обработчики Telegram и код доступа к хранилищам находятся в отдельных пакетах.

### Дерево основных модулей

```text
TLT_TG_AggregatorManager/
├── main.py                       запуск Telethon и Uvicorn
├── configs/                      профили, адреса, флаги
├── fast_api/
│   ├── app_*/                    маршруты и модели запросов
│   └── _tests/                   контракты диалогов и папок
├── telethon_manager/
│   ├── telethon_clients_manager.py
│   ├── telethon_handlers/        обработчики событий
│   └── telethon_attrs_chains/    извлечение полей Telegram
├── utils_specific/               сборка события и вебхук
├── utils_common/                 файлы, JSON и вспомогательный код
├── db_postgres/
│   ├── postgres_conn/            подключения и сессии SQLAlchemy
│   ├── postgres_init/            инициализация таблиц
│   ├── postgres_models/          конфигурации и роли
│   └── postgres_queries/         чтение и обновление конфигураций
├── s3_async_managers/            клиенты S3
├── admin_panel/                  вход SQLAdmin и шаблоны
├── meta_classes/                 реализация Singleton
├── docker_compose/               локальный MinIO
└── _docs/                        описания событий и пример systemd
```

### Где искать изменение

| Задача | Откуда начать |
| --- | --- |
| Изменить HTTP-контракт | В пакете нужной операции сопоставьте `router_*.py` со `scheme_*.py`. Регистрацию маршрута проверьте в `main.py`. |
| Добавить поле события | В `telethon_attrs_chains` найдите путь к атрибуту Telethon. Проверьте соответствующий обработчик и итоговый JSON в `utils_specific`. |
| Изменить хранение | Модель конфигурации и запросы лежат в `db_postgres`. Сохранение вложений запускает обработчик, а клиент S3 создаётся в `s3_async_managers`. |

В коде — [`main.py`](main.py), [`PROJECT_ARCHITECTURE.md`](PROJECT_ARCHITECTURE.md).

<a id="start"></a>

## Запуск и подключение клиента

Запускайте `main.py` из корня проекта. Эта точка входа подготавливает таблицы и запускает клиентов Telethon перед HTTP-сервером.

### Подготовка окружения

| Что подготовить | Как использует сервис |
| --- | --- |
| Python 3.12 и зависимости | Создайте окружение и установите версии из `requirements.txt`. |
| PostgreSQL | Подготовьте доступную базу и пользователя с правом создания таблиц. База должна быть доступна до запуска `main.py`. |
| Семь локальных INI-файлов | Настройте профили API, SQLAdmin, PostgreSQL, Telegram, прокси, агрегатора и S3. Список файлов приведён в разделе «Подключения и хранение». |
| Telegram и приёмник вебхуков | Для живых диалогов понадобится авторизованный клиент. Для доставки событий укажите доступный адрес агрегатора. Для сохранения вложений в S3 подготовьте объектное хранилище. |

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

### Порядок запуска

```mermaid
flowchart LR
    N0["PostgreSQL · Создание таблиц"] --> N1["Конфигурации · Чтение из БД"] --> N2["Telethon · Клиенты и задачи"] --> N3["Uvicorn · HTTP API"]
```

Для пользовательского аккаунта менеджер восстанавливает StringSession из базы либо создаёт SQLite-сессию в `TELETHON_SESSIONS/`. Новую авторизацию можно завершить по телефону или QR-коду. Бот подключается со своим токеном.

### Первая проверка

| Интерфейс | Что проверить |
| --- | --- |
| `/docs` · `/redoc` | Откройте адрес из `API_HOST` и `API_PORT` активного профиля. В Swagger UI раскройте `tlt_api_health_check` и выполните POST с полями username и password. |
| `tlt_clients_tasks_status` | Сопоставьте `telethon_clients`, `running_async_tasks` и `event_handlers`. Пустой список клиентов совместим с доступным HTTP API. |
| `/admin_panel` | SQLAdmin использует учётные записи из PostgreSQL. Список `admin_panel_views` в `main.py` пуст. |

В коде — [`main.py`](main.py), [`requirements.txt`](requirements.txt), [`telethon_manager/telethon_clients_manager.py`](telethon_manager/telethon_clients_manager.py).

<a id="events"></a>

## От события Telegram до вебхука

На примере нового сообщения с фото видно, почему у одного события могут быть и данные автора, и ссылка на файл.

### Путь сообщения с фотографией

```mermaid
flowchart LR
    TG["Telegram"] --> E["NewMessage"]
    E -->|Текст и поля автора| J["JSON события"]
    E -->|Фото| F["Временный файл"]
    F -->|Локальная копия| D["Архив на диске"]
    F -->|Загрузка| S["Объект S3"]
    S -->|Бакет и ключ| J
    J -->|POST| A["Агрегатор"]
```

| Этап | Что происходит |
| --- | --- |
| Получение | Telethon вызывает обработчик NewMessage. Он извлекает текст, идентификаторы и атрибуты сообщения по цепочкам из `telethon_attrs_chains`. |
| Автор | Для NewMessage и MessageEdited недостающие поля автора дополняются через `get_sender()`, затем при необходимости через `get_entity()`. Имя пользователя и телефон могут остаться пустыми. |
| Вложение | Обработчик скачивает фото во временный каталог. Флаги `SERVER_SAVE_MESSAGE_*` и `S3_SAVE_MESSAGE_*` управляют локальной копией и записью в бакет. При успешной загрузке событие получает `s3_bucket` и `s3_key`. |
| Доставка | Сервис оставляет JSON-совместимые поля и отправляет POST на `/global_msg_aggregator/global_api_webhooks/`. В теле передаются `auth_data`, source, operation и `event_data`. |

### Какие события доходят до агрегатора

При текущих флагах включены NewMessage, MessageEdited и MessageDeleted. Всего Telethon регистрирует десять обработчиков. Например, обработка MessageRead отключена, а Album не отправляет отдельный вебхук.

> **При недоступном агрегаторе.** Отправитель фиксирует ошибку HTTP или тайм-аут в журнале. В этом пути нет постоянной очереди и автоматического повтора доставки. Для сверки ищите конкретное событие на стороне получателя.

В коде — [`telethon_manager/telethon_register_handlers.py`](telethon_manager/telethon_register_handlers.py), [`utils_specific/send_event_data_webhook.py`](utils_specific/send_event_data_webhook.py).

<a id="dialogs"></a>

## Диалоги, папки и архив

Веб-клиент начинает со списка диалогов выбранных конфигураций. Для чтения продолжения переписки он передаёт имя конфигурации, идентификатор собеседника и последний полученный номер сообщения.

### Как веб-клиент получает новые сообщения

```mermaid
sequenceDiagram
    participant W as Веб-клиент
    participant M as TLT Manager
    participant T as Telegram
    W->>M: get_dialog_messages_live
    M->>T: get_messages(min_id=after_message_id)
    T-->>M: Сообщения выбранного диалога
    M-->>W: live_messages и latest_message_id
```

### Три представления переписки

| Что открыли | Источник и правила выборки |
| --- | --- |
| Диалог | `get_dialog_messages_live` читает Telegram через активный клиент. Без курсора возвращает последние сообщения, по умолчанию до 50. В ответе они упорядочены от старых к новым. |
| Папка Telegram | Фильтр берётся из Telegram. Сервис применяет его к снимку обычных и архивных диалогов, учитывает закрепления и затем ограничивает выдачу. Снимок хранится в памяти до 60 секунд, максимум 64 записи кеша. |
| Архив Telegram | `get_telegram_archive_dialogs` читает системную папку 1. Операции `archive_telegram_peers` и `unarchive_telegram_peers` меняют расположение диалогов в самом Telegram. |

> **Где искать историю переписки.** За постраничную выдачу сохранённой истории отвечает отдельный сервис MessengerAgregator Analytics. В этом менеджере доступны живые сообщения Telegram и состав его папок.

Операции с папками требуют пользовательского аккаунта. Проверяются владелец конфигурации и авторизация клиента. Для фильтра доступны включения, исключения и закреплённые собеседники.

В коде — [`fast_api/app_dialog_messages_live/`](fast_api/app_dialog_messages_live/), [`fast_api/app_get_telegram_folder_dialogs/`](fast_api/app_get_telegram_folder_dialogs/).

<a id="storage"></a>

## Подключения и хранение

`configs/environments.py` выбирает секции локальных INI-файлов для текущего окружения. В них заданы адреса, имена бакетов и данные входа.

### Что подключается к сервису

| Профиль в корне проекта | Назначение |
| --- | --- |
| `.configs_api.ini` | Адрес и порт HTTP API, входные учётные данные и ключ сессии. |
| `.configs_telegram.ini` | API ID и API hash приложения Telegram. |
| `.configs_proxy.ini` | Параметры прокси для подключения клиентов к Telegram. |
| `.configs_postgres.ini` | Сервер, порт, имя базы и доступ SQLAlchemy. |
| `.configs_s3_aws_api.ini` | S3 endpoint, регион, бакет по умолчанию и ключи доступа. |
| `.configs_aggregator.ini` | Адрес внешнего HTTP-приёмника и учётные данные для вебхука. |
| `.configs_sqladmin.ini` | Учётные записи для начальной настройки панели. |

### Где искать данные после запроса

| Хранилище | Что в нём находится |
| --- | --- |
| PostgreSQL · `telethon_config` | Веб-аккаунт, тип клиента, параметры авторизации, строка сессии, прокси и флаги `telethon_is_active` и `used_for_messages`. |
| PostgreSQL · `admin_auth_role` | Пользователи и роли SQLAdmin. Учётные данные входящих HTTP-запросов проверяются по профилю API. |
| Локальная файловая система | `TELETHON_SESSIONS` — файлы сессий. `TEMP_QRCODE_IMAGES` — QR-коды. `TEMP_TELETHON_TEMP_FILES` — загрузки. `TEMP_TELETHON_ARCHIVE_FILES` — сохранённые копии. |
| S3 / MinIO | Объект адресуется парой «бакет + ключ». `get_s3_storage_object` выдаёт подписанный URL для GET. Если срок не задан, действует значение из `configs/options.py` — 15 секунд. |
| Оперативная память | Менеджер держит клиентов, задачи и обработчики. Кеш снимков диалогов также живёт в процессе. |

> **Локальный MinIO.** Для MinIO в каталоге `docker_compose/` подготовьте .env и выполните `docker compose up -d` из этого каталога. PostgreSQL и приложение запускаются отдельно. Redis в текущей конфигурации отключён.

В коде — [`configs/environments.py`](configs/environments.py), [`configs/options.py`](configs/options.py), [`docker_compose/docker-compose.yaml`](docker_compose/docker-compose.yaml).

<a id="guide"></a>

## Проверка одного диалога

Сценарий подходит для уже подключённого пользовательского аккаунта. Все операции выполняются в Swagger UI по адресу `/docs`. Имена полей ниже совпадают с контрактом API.

### От открытого API до первого сообщения

| Шаг | Операция | Что проверить в ответе |
| --- | --- | --- |
| 1 | `tlt_api_health_check` | Передайте username и password на верхнем уровне JSON. Ответ содержит сообщение о доступности API. |
| 2 | `tlt_clients_tasks_status` | Передайте те же поля. В `telethon_clients` найдите имя своей активной конфигурации. |
| 3 | `get_dialogs_by_configs` | Укажите `auth_data`, `web_account_data` и `dialogs_request_data.selected_configs`. Возьмите `peer_id`, `peer_type` и `peer_storage_type` из `dialogs_by_config`. |
| 4 | `get_dialog_messages_live` | Подставьте значения в запрос ниже. Для следующего опроса передайте `latest_message_id` из ответа как `after_message_id`. |

### Пример тела запроса для шага 4

```json
{
  "auth_data": {"username": "<логин API>", "password": "<пароль API>"},
  "web_account_data": {
    "web_account_id": "<ID владельца>",
    "web_account_username": "<имя владельца>"
  },
  "dialog_request_data": {
    "messenger_type": "telegram",
    "config_name": "<имя из telethon_clients>",
    "peer_id": 12345, "peer_type": "user", "peer_storage_type": "user",
    "messages_limit": 10
  }
}
```

Значения в угловых скобках, пример ID 12345 и оба типа собеседника замените данными своего диалога. В ответе проверьте `returned_count`, `live_messages` и `latest_message_id`.

### Если результат пуст

Если конфигурация попала в `missing_configs`, сверьте имя и владельца с запущенным клиентом. Если `returned_count` равен нулю при заданном курсоре, проверьте, появились ли в Telegram сообщения новее `after_message_id`.

В коде — [`fast_api/app_dialogs_by_configs/`](fast_api/app_dialogs_by_configs/), [`fast_api/app_dialog_messages_live/`](fast_api/app_dialog_messages_live/).

<a id="api"></a>

## Справочник HTTP API

Все 35 прикладных маршрутов используют POST и общий префикс `/tg_tlt_aggregator_api`. Ниже приведены суффиксы путей. Полные тела запросов доступны в `/docs` и /openapi.json.

### Число операций по назначению

| Группа | Число маршрутов |
|---|---:|
| Состояние и конфигурации | ▰▰▰▰▰▰ **6** |
| Клиенты и авторизация | ▰▰▰▰▰▰▰ **7** |
| Диалоги и отправка | ▰▰▰▰▰▰▰ **7** |
| Получение файлов | ▰▰▰ **3** |
| Папки пользователя | ▰▰▰▰▰▰▰▰▰ **9** |
| Архив Telegram | ▰▰▰ **3** |

### Пути запросов

| Группа | Маршруты после общего префикса |
| --- | --- |
| Состояние и конфигурации |  `tlt_api_health_check` ·  `tlt_clients_tasks_status` ·  `get_tg_configs_by_web_acc` ·  `get_tg_msgs_configs_by_web_acc` ·  `activate_messages_configs` ·  `deactivate_messages_configs` |
| Клиенты и авторизация |  `start_new_telegram_tlt_client` ·  `complete_tg_client_phone_auth` ·  `get_qrcode_image_file` ·  `complete_tg_client_qrcode_auth` ·  `stop_tg_clients` ·  `stop_clear_tg_clients` ·  `reconnect_authed_tg_clients` |
| Диалоги и отправка |  `find_telegram_user_data` ·  `get_dialogs_by_configs` ·  `get_dialog_messages_live` ·  `send_dialog_message` ·  `send_dialog_files` ·  `send_telegram_message` ·  `send_telegram_files` |
| Получение файлов |  `get_file_by_message` ·  `get_tlt_server_file` ·  `get_s3_storage_object` |
| Папки пользователя |  `get_telegram_folders` ·  `get_telegram_folder` ·  `get_telegram_folder_dialogs` ·  `create_telegram_folder` ·  `update_telegram_folder` ·  `delete_telegram_folder` ·  `reorder_telegram_folders` ·  `preview_folder_candidates` ·  `resolve_peers_for_folder` |
| Архив Telegram |  `get_telegram_archive_dialogs` ·  `archive_telegram_peers` ·  `unarchive_telegram_peers` |

Отправка файлов использует multipart/form-data. В `send_dialog_files` передайте поля авторизации, веб-аккаунт, конфигурацию, параметры собеседника и список files.

В коде — [`main.py`](main.py), [`fast_api/`](fast_api/).

<a id="runbook"></a>

## Диагностика и проверка

Начинайте с операции, на которой расходятся ожидаемый и фактический результат. Доступность HTTP, состояние Telegram-клиента и получение вебхука проверяются по отдельности.

| Наблюдение | Где проверить |
| --- | --- |
| HTTP API не поднялся | Проверьте доступность PostgreSQL, выбранные INI-профили и журнал `main.py`. Инициализация клиентов Telethon предшествует запуску Uvicorn. |
| API отвечает 401 | Сверьте учётные данные с активным профилем API. Для health и status поля username и password лежат прямо в JSON. |
| События нет у агрегатора | Сверьте тип события с `HANDLE_*` в `configs/options.py`. В журнале отправителя найдите ответ вебхука или ошибку подключения. Проверьте адрес и получение запроса у агрегатора. |
| Вместо файла пришёл JSON | Для файловых маршрутов HTTP 200 может сопровождать прикладную ошибку. Смотрите Content-Type, `get_file_error` и `get_file_msg`. Для S3 сверьте бакет, ключ и срок ссылки. |
| Не удаётся открыть папку | Сверьте владельца и тип клиента. При 429 прочитайте время ожидания Telegram в detail. Для пользовательских папок действуют ID от 2 до 255. |
| После остановки пропали задачи | При завершении процесса менеджер отключает клиентов и отменяет задачи. После запуска проверьте флаг активности в базе и списки `tlt_clients_tasks_status`. |

### Тесты в репозитории

```bash
python -m unittest fast_api._tests.test_dialogs_api_contract
python -m unittest fast_api._tests.test_telegram_folders_api_contract
python -m unittest utils_specific._tests.test_enrich_sender_profile_data
```

Первые два модуля проверяют контракт диалогов и папок. Третий проверяет, как дополняется профиль отправителя, когда Telegram возвращает неполные данные.

> **Для сопровождения.** `PROJECT_ARCHITECTURE.md` описывает поля API и архитектурные решения. В `_docs/_docs_event_params_descr/` собраны описания событий, а в `_docs/_docs_server_linux/` — пример запуска через systemd.

В коде — [`PROJECT_ARCHITECTURE.md`](PROJECT_ARCHITECTURE.md), [`_docs/_docs_event_params_descr/`](_docs/_docs_event_params_descr/), [`_docs/_docs_server_linux/`](_docs/_docs_server_linux/).
