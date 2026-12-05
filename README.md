<a id="overview"></a>

# TLT TG Aggregator Manager

[English](README_ENG.MD) · [Русский](README_RU.md) · [English (PDF)](README_ENG.PDF) · [Русский (PDF)](README.PDF)

The service connects user accounts and bots to Telegram. A web application uses the HTTP API to retrieve dialogs and send messages. An external aggregator receives Telegram events through a webhook.

### Services and data flow

```mermaid
flowchart LR
    W["Web application"] -->|HTTP API| M["TLT Manager · FastAPI and Telethon"]
    T["Telegram"] <-->|MTProto| M
    M -->|JSON webhook| A["External aggregator"]
    M <-->|SQL| P[("PostgreSQL")]
    M <-->|S3 API| S[("S3 / MinIO")]
    M <-->|Files| D["Local disk"]
```

FastAPI and the Telethon clients share one asyncio process, so an HTTP request can use an existing Telegram session. On startup, the manager reads its configuration from PostgreSQL.

### Contents

- [Project structure](#structure)
- [Startup and client connections](#start)
- [From Telegram event to webhook](#events)
- [Dialogs, folders, and the archive](#dialogs)
- [Connections and storage](#storage)
- [Check a single dialog](#guide)
- [HTTP API reference](#api)
- [Troubleshooting and verification](#runbook)

> **Example: an incoming photo.** When someone sends a photo, the web client can retrieve the new message in the live dialog. The aggregator receives a JSON webhook with the bucket and object key it can use to request a temporary link to the stored photo.

<a id="structure"></a>

## Project structure

The entry point assembles the application. Separate packages define the HTTP API, handle Telegram events, and access storage.

### Main modules

```text
TLT_TG_AggregatorManager/
├── main.py                       starts Telethon and Uvicorn
├── configs/                      profiles, addresses, and flags
├── fast_api/
│   ├── app_*/                    routes and request models
│   └── _tests/                   dialog and folder API contracts
├── telethon_manager/
│   ├── telethon_clients_manager.py
│   ├── telethon_handlers/        event handlers
│   └── telethon_attrs_chains/    Telegram field extraction
├── utils_specific/               event assembly and webhook delivery
├── utils_common/                 file, JSON, and other helpers
├── db_postgres/
│   ├── postgres_conn/            SQLAlchemy connections and sessions
│   ├── postgres_init/            table initialization
│   ├── postgres_models/          configurations and roles
│   └── postgres_queries/         configuration reads and updates
├── s3_async_managers/            S3 clients
├── admin_panel/                  SQLAdmin login and templates
├── meta_classes/                 Singleton implementation
├── docker_compose/               local MinIO
└── _docs/                        event descriptions and a systemd example
```

### Where to make changes

| Task | Where to start |
| --- | --- |
| Change an HTTP API contract | In the package for the operation, compare `router_*.py` with its corresponding `scheme_*.py`. Check the route registration in `main.py`. |
| Add an event field | Find the path to the Telethon attribute in `telethon_attrs_chains`. Check the event handler and the final JSON in `utils_specific`. |
| Change how data is stored | The configuration model and its queries are in `db_postgres`. The event handler starts saving attachments, and `s3_async_managers` creates the S3 client. |

Source files: [`main.py`](main.py), [`PROJECT_ARCHITECTURE.md`](PROJECT_ARCHITECTURE.md).

<a id="start"></a>

## Startup and client connections

Run `main.py` from the project root. It prepares the database tables and starts the Telethon clients before starting the HTTP server.

### Environment setup

| Requirement | How the service uses it |
| --- | --- |
| Python 3.12 and dependencies | Create a virtual environment and install the versions in `requirements.txt`. |
| PostgreSQL | Provide a database and a user with permission to create tables. The database must be reachable before you start `main.py`. |
| Seven local INI files | Configure the API, SQLAdmin, PostgreSQL, Telegram, proxy, aggregator, and S3 profiles. The Connections and storage section lists the filenames. |
| Telegram and a webhook receiver | Live dialogs require an authorized client. To deliver events, configure a reachable aggregator URL. To save attachments in S3, provide an object store. |

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

### Startup sequence

```mermaid
flowchart LR
    N0["PostgreSQL · Create tables"] --> N1["Configuration · Read from database"] --> N2["Telethon · Clients and tasks"] --> N3["Uvicorn · HTTP API"]
```

For a user account, the manager restores a `StringSession` from the database or creates a SQLite session in `TELETHON_SESSIONS/`. To authorize a new session, use a phone number or QR code. A bot connects with its token.

### First checks

| Interface | What to check |
| --- | --- |
| `/docs` · `/redoc` | Open the address specified by `API_HOST` and `API_PORT` in the active profile. In Swagger UI, expand `tlt_api_health_check` and send a POST request with `username` and `password`. |
| `tlt_clients_tasks_status` | Compare `telethon_clients`, `running_async_tasks`, and `event_handlers`. The HTTP API can be available even when the client list is empty. |
| `/admin_panel` | SQLAdmin uses accounts stored in PostgreSQL. The `admin_panel_views` list in `main.py` is empty. |

Source files: [`main.py`](main.py), [`requirements.txt`](requirements.txt), [`telethon_manager/telethon_clients_manager.py`](telethon_manager/telethon_clients_manager.py).

<a id="events"></a>

## From Telegram event to webhook

A message with a photo shows how sender details and a reference to the stored attachment end up in the same event.

### How a photo message reaches the aggregator

```mermaid
flowchart LR
    TG["Telegram"] --> E["NewMessage"]
    E -->|Text and sender fields| J["Event JSON"]
    E -->|Photo| F["Temporary file"]
    F -->|Local copy| D["Disk archive"]
    F -->|Upload| S["S3 object"]
    S -->|Bucket and key| J
    J -->|POST| A["Aggregator"]
```

| Stage | What happens |
| --- | --- |
| Receive | Telethon calls the `NewMessage` handler. The handler extracts text, IDs, and message attributes using the paths in `telethon_attrs_chains`. |
| Identify the sender | For `NewMessage` and `MessageEdited`, the handler fills in missing sender fields using `get_sender()` and, if needed, `get_entity()`. The username and phone number may still be empty. |
| Save the attachment | The handler downloads the photo to a temporary directory. The `SERVER_SAVE_MESSAGE_*` and `S3_SAVE_MESSAGE_*` flags control local copies and S3 storage. A successful upload adds `s3_bucket` and `s3_key` to the event. |
| Deliver | The service keeps the JSON-compatible fields and sends a POST request to `/global_msg_aggregator/global_api_webhooks/`. The body contains `auth_data`, `source`, `operation`, and `event_data`. |

### Which events reach the aggregator?

Telethon registers ten handlers. The current flags enable `NewMessage`, `MessageEdited`, and `MessageDeleted`. Processing is disabled for `MessageRead`, and `Album` does not send a separate webhook.

> **If the aggregator is unavailable.** The sender logs HTTP errors and timeouts. Webhook delivery has no persistent queue or automatic retries. To confirm receipt, look for the specific event on the receiver.

Source files: [`telethon_manager/telethon_register_handlers.py`](telethon_manager/telethon_register_handlers.py), [`utils_specific/send_event_data_webhook.py`](utils_specific/send_event_data_webhook.py).

<a id="dialogs"></a>

## Dialogs, folders, and the archive

The web client first lists dialogs for the selected configurations. To fetch newer messages, it sends the configuration name, peer ID, and ID of the last message it received.

### How the web client retrieves new messages

```mermaid
sequenceDiagram
    participant W as Web client
    participant M as TLT Manager
    participant T as Telegram
    W->>M: get_dialog_messages_live
    M->>T: get_messages(min_id=after_message_id)
    T-->>M: Messages in the selected dialog
    M-->>W: live_messages and latest_message_id
```

### Three views of a conversation

| View | Data source and selection rules |
| --- | --- |
| Dialog | `get_dialog_messages_live` reads from Telegram through the active client. Without a cursor, it returns the most recent messages (up to 50 by default), ordered from oldest to newest. |
| Telegram folder | The service gets the folder filter from Telegram and applies it to a snapshot of regular and archived dialogs. It accounts for pinned dialogs before limiting the results. Snapshots stay in memory for up to 60 seconds, with at most 64 cache entries. |
| Telegram archive | `get_telegram_archive_dialogs` reads system folder 1. The `archive_telegram_peers` and `unarchive_telegram_peers` operations move dialogs in Telegram itself. |

> **Where to find saved message history.** A separate service, MessengerAgregator Analytics, provides paginated access to saved history. This manager provides live Telegram messages and folder membership.

Folder operations require a user account. The service checks the configuration owner and the client’s authorization. Folder filters support included, excluded, and pinned peers.

Source files: [`fast_api/app_dialog_messages_live/`](fast_api/app_dialog_messages_live/), [`fast_api/app_get_telegram_folder_dialogs/`](fast_api/app_get_telegram_folder_dialogs/).

<a id="storage"></a>

## Connections and storage

`configs/environments.py` selects the sections of the local INI files for the current environment. Those sections specify addresses, bucket names, and credentials.

### Connection profiles

| Profile in the project root | Purpose |
| --- | --- |
| `.configs_api.ini` | HTTP API host and port, credentials for incoming requests, and session key. |
| `.configs_telegram.ini` | Telegram application API ID and API hash. |
| `.configs_proxy.ini` | Proxy settings for client connections to Telegram. |
| `.configs_postgres.ini` | Database host, port, name, and SQLAlchemy credentials. |
| `.configs_s3_aws_api.ini` | S3 endpoint, region, default bucket, and access keys. |
| `.configs_aggregator.ini` | External HTTP receiver address and webhook credentials. |
| `.configs_sqladmin.ini` | Accounts used during initial admin panel setup. |

### Where data lives after a request

| Storage | Contents |
| --- | --- |
| PostgreSQL · `telethon_config` | Web account, client type, authorization settings, session string, proxy, and the `telethon_is_active` and `used_for_messages` flags. |
| PostgreSQL · `admin_auth_role` | SQLAdmin users and roles. The service checks incoming HTTP credentials against the API profile. |
| Local filesystem | `TELETHON_SESSIONS` holds session files, `TEMP_QRCODE_IMAGES` holds QR codes, `TEMP_TELETHON_TEMP_FILES` holds downloads, and `TEMP_TELETHON_ARCHIVE_FILES` holds saved copies. |
| S3 / MinIO | A bucket and key identify each object. `get_s3_storage_object` returns a presigned GET URL. Its default lifetime is 15 seconds, as set in `configs/options.py`. |
| Process memory | The manager keeps clients, tasks, event handlers, and cached dialog snapshots in memory. |

> **Local MinIO.** Create a `.env` file in `docker_compose/` and run `docker compose up -d` from that directory. Start PostgreSQL and the application separately. Redis is disabled in the current configuration.

Source files: [`configs/environments.py`](configs/environments.py), [`configs/options.py`](configs/options.py), [`docker_compose/docker-compose.yaml`](docker_compose/docker-compose.yaml).

<a id="guide"></a>

## Check a single dialog

Use an already connected user account for this walkthrough. Run each operation in Swagger UI at `/docs`. The field names below match the API contract.

### From health check to first message

| Step | Operation | What to send and check |
| --- | --- | --- |
| 1 | `tlt_api_health_check` | Send `username` and `password` at the top level of the JSON body. The response confirms that the API is available. |
| 2 | `tlt_clients_tasks_status` | Send the same fields. Find the name of your active configuration in `telethon_clients`. |
| 3 | `get_dialogs_by_configs` | Supply `auth_data`, `web_account_data`, and `dialogs_request_data.selected_configs`. Copy `peer_id`, `peer_type`, and `peer_storage_type` from `dialogs_by_config`. |
| 4 | `get_dialog_messages_live` | Use those values in the request below. On the next poll, send the response’s `latest_message_id` as `after_message_id`. |

### Example request body for step 4

```json
{
  "auth_data": {"username": "<API username>", "password": "<API password>"},
  "web_account_data": {
    "web_account_id": "<owner ID>",
    "web_account_username": "<owner username>"
  },
  "dialog_request_data": {
    "messenger_type": "telegram",
    "config_name": "<name from telethon_clients>",
    "peer_id": 12345, "peer_type": "user", "peer_storage_type": "user",
    "messages_limit": 10
  }
}
```

Replace the angle-bracket placeholders, sample ID `12345`, and both peer type values with the values for your dialog. Check `returned_count`, `live_messages`, and `latest_message_id` in the response.

### If the result is empty

If the configuration appears in `missing_configs`, check its name and owner against the running client. If `returned_count` is zero when you supply a cursor, check whether Telegram has any messages newer than `after_message_id`.

Source files: [`fast_api/app_dialogs_by_configs/`](fast_api/app_dialogs_by_configs/), [`fast_api/app_dialog_messages_live/`](fast_api/app_dialog_messages_live/).

<a id="api"></a>

## HTTP API reference

All 35 application routes use POST and share the prefix `/tg_tlt_aggregator_api`. The table lists the path suffixes. For the full request schemas, see `/docs` or `/openapi.json`.

### Operations by purpose

| Group | Route count |
|---|---:|
| Status and configuration | ▰▰▰▰▰▰ **6** |
| Clients and authorization | ▰▰▰▰▰▰▰ **7** |
| Dialogs and sending messages | ▰▰▰▰▰▰▰ **7** |
| File retrieval | ▰▰▰ **3** |
| User folders | ▰▰▰▰▰▰▰▰▰ **9** |
| Telegram archive | ▰▰▰ **3** |

### Request paths

| Group | Path suffixes |
| --- | --- |
| Status and configuration | `tlt_api_health_check` · `tlt_clients_tasks_status` · `get_tg_configs_by_web_acc` · `get_tg_msgs_configs_by_web_acc` · `activate_messages_configs` · `deactivate_messages_configs` |
| Clients and authorization | `start_new_telegram_tlt_client` · `complete_tg_client_phone_auth` · `get_qrcode_image_file` · `complete_tg_client_qrcode_auth` · `stop_tg_clients` · `stop_clear_tg_clients` · `reconnect_authed_tg_clients` |
| Dialogs and sending messages | `find_telegram_user_data` · `get_dialogs_by_configs` · `get_dialog_messages_live` · `send_dialog_message` · `send_dialog_files` · `send_telegram_message` · `send_telegram_files` |
| File retrieval | `get_file_by_message` · `get_tlt_server_file` · `get_s3_storage_object` |
| User folders | `get_telegram_folders` · `get_telegram_folder` · `get_telegram_folder_dialogs` · `create_telegram_folder` · `update_telegram_folder` · `delete_telegram_folder` · `reorder_telegram_folders` · `preview_folder_candidates` · `resolve_peers_for_folder` |
| Telegram archive | `get_telegram_archive_dialogs` · `archive_telegram_peers` · `unarchive_telegram_peers` |

File uploads use `multipart/form-data`. For `send_dialog_files`, supply the authorization fields, web account, configuration, peer parameters, and `files` list.

Source files: [`main.py`](main.py), [`fast_api/`](fast_api/).

<a id="runbook"></a>

## Troubleshooting and verification

Start with the first operation that gives an unexpected result. Check HTTP availability, Telegram client status, and webhook receipt separately.

| Symptom | What to check |
| --- | --- |
| The HTTP API fails to start | Check PostgreSQL connectivity, the selected INI profiles, and the `main.py` log. Telethon clients initialize before Uvicorn starts. |
| The API returns 401 | Check the credentials against the active API profile. The health and status operations expect `username` and `password` at the top level of the JSON body. |
| An event is missing at the aggregator | Check the event type against the `HANDLE_*` flags in `configs/options.py`. Look for the webhook response or connection error in the sender log. Verify the receiver address and check whether the aggregator received the request. |
| A file request returns JSON | File routes can return HTTP 200 even when the operation fails. Inspect `Content-Type`, `get_file_error`, and `get_file_msg`. For S3, check the bucket, key, and URL expiration. |
| A folder fails to open | Check the configuration owner and client type. For HTTP 429, read the Telegram wait time in `detail`. User folder IDs range from 2 to 255. |
| Tasks disappear after shutdown | On shutdown, the manager disconnects clients and cancels tasks. After restarting, check the active flag in the database and the lists returned by `tlt_clients_tasks_status`. |

### Repository tests

```bash
python -m unittest fast_api._tests.test_dialogs_api_contract
python -m unittest fast_api._tests.test_telegram_folders_api_contract
python -m unittest utils_specific._tests.test_enrich_sender_profile_data
```

The first two modules verify the dialog and folder API contracts. The third checks how the service fills in a sender profile when Telegram returns incomplete data.

> **Maintenance references.** `PROJECT_ARCHITECTURE.md` describes API fields and architectural decisions. Event descriptions are in `_docs/_docs_event_params_descr/`. For a systemd example, see `_docs/_docs_server_linux/`.

Source files: [`PROJECT_ARCHITECTURE.md`](PROJECT_ARCHITECTURE.md), [`_docs/_docs_event_params_descr/`](_docs/_docs_event_params_descr/), [`_docs/_docs_server_linux/`](_docs/_docs_server_linux/).
