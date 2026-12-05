# CareLog design

This file describes what the system is today. The reasons behind each choice,
and the alternatives that were rejected, are in [decisions.md](decisions.md).
References like [ADR-5] point to entries in that file.

## 1. Overview

CareLog is a chronic disease management app where patients store their health
data and record their health journey: blood tests, scans, medical history and
episodes such as a blood sugar spike. Patients can also set reminders, for
example to take medication, drink water or check blood pressure.

The app is not tied to any one condition. Patients define what they track using
trackers and fields, and a few editable templates (glucose, blood pressure,
pain, episode) are provided as a starting point. [ADR-3]

CareLog is a portfolio and learning project. It is not intended for real
patients' health data, and it gives no medical advice or interpretation.
[ADR-16]

### V1 scope

- Accounts and login for the patient (one primary user type, no caregiver or
  doctor accounts)
- Trackers, fields and entries with create, read, update and delete
- Reminders for medication, routines and measurements, with adherence logging
- File attachments (scans, photos)
- Offline use on Android, with sync between a user's devices
- Account deletion

### Out of v1

Caregiver and doctor accounts, push notifications, password reset by email,
field-level sync merging, PDF export, server-side charts, medical alerts or
interpretation, unit conversion, a web front end, iOS, and scaling work beyond
the estimate in section 8.

## 2. Architecture

CareLog has two main parts: a native Android app and a Django back end.
The app works offline using its own local database, and the back end keeps
each user's devices in agreement. The diagram below shows how the pieces
connect. [ADR-4]

```text
        ANDROID APP (native)                         BACK END
┌───────────────────────────────┐        ┌──────────────────────────────┐
│ UI                            │        │ Django + DRF (stateless)     │
│   │                           │        │  ├─ API layer (views,        │
│ Local DB (Room / SQLite)      │  HTTPS │  │  serializers, permissions)│
│   │          │                │◄──────►│  ├─ Auth (JWT)               │
│ Sync engine  Reminder         │  JSON  │  ├─ Sync service             │
│ (WorkManager) scheduler       │        │  └─ File service             │
│   │          (AlarmManager)   │        └───────┬──────────────┬───────┘
│ API client + secure token     │                │              │
│ storage                       │        ┌───────▼──────┐ ┌─────▼────────┐
└──────────────┬────────────────┘        │ PostgreSQL   │ │ Object store │
               │                         │ (all records)│ │ (S3/MinIO)   │
               └─── direct upload/download via presigned URLs ──┘
```

### Android app

**Local database (Room).** The app reads and writes its data in an on-device
SQLite database, so every feature works without a network connection. Records
created or changed while offline are marked as pending until they are synced.

**Sync engine.** Runs in the background with WorkManager. It sends pending
changes to the server (push), then fetches changes made on other devices
(pull). It retries automatically after failures and keeps its place using the
cursor returned by the server. [ADR-5] [ADR-8]

**Reminder scheduler.** Reads reminders from the local database and sets alarms
on the phone, so reminders fire even without a connection. The server never
triggers them. [ADR-12]

**API client and token storage.** Sends HTTPS requests to the back end,
attaches the access token, refreshes it when it expires, and keeps the refresh
token in Android's secure storage. [ADR-10]

### Django back end

**API layer.** Django REST Framework views, serializers and permissions. It
checks that the caller is logged in, validates the input, limits every query to
the caller's own data, and returns JSON in the standard error format. It holds
no business logic of its own.

**Sync service.** Contains the sync rules: it assigns each change a version and
a position in the user's change sequence, detects conflicts, ignores duplicate
requests, and applies each push inside a database transaction. It is separate
from the views so it can be tested on its own. Every write to synced data,
including the plain create, update and delete endpoints, goes through this
service so that versions and sequence numbers are always assigned in one place.
[ADR-5] [ADR-7] [ADR-8] [ADR-15]

**Auth.** Registers users, logs them in, and issues short-lived access tokens
and rotating refresh tokens. It also handles logout and account deletion.
[ADR-10]

**File service.** Creates short-lived presigned URLs so the app can upload and
download scans and photos directly from object storage. It stores only the
metadata for each file (owner, key, size, checksum). The server never handles
the file contents. [ADR-11]

The back end is stateless. It keeps nothing in memory between requests, so all
state lives in PostgreSQL and object storage.

### PostgreSQL

The source of truth for all records: users, trackers, entries, reminders, sync
state and file metadata. It enforces integrity through constraints and
transactions, and the locking that prevents race conditions happens here.
[ADR-2] [ADR-8]

### Object storage

S3-compatible storage (MinIO in development) that holds the files users attach
to entries. Each file is reachable only through a presigned URL issued for its
owner. [ADR-11]

## 3. Data model

### Sync records

Four kinds of record are synced. Each one is a unit that is versioned and
conflict-checked as a whole [ADR-6]:

| Sync type | Contains |
|---|---|
| `tracker` | The tracker and its fields |
| `entry` | The entry and its values |
| `reminder` | The reminder |
| `reminder_log` | One adherence record |

Fields belong to their tracker and values belong to their entry. They have no
version of their own, and a change to any of them is a change to the parent.

### Columns shared by every sync record

| Column | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key, generated by the client |
| `user` | FK to User | Owner. Every query is filtered by it |
| `version` | integer | Starts at 1, increases by 1 with each accepted change |
| `server_seq` | bigint | Position in the user's change sequence [ADR-5] |
| `deleted` | boolean | Tombstone flag [ADR-9] |
| `created_at`, `updated_at` | timestamptz | Server time |

### Tables

**Tracker** (sync record). `name`, `icon`, `template_key` (nullable),
`archived`.

**Field** (belongs to a tracker). `tracker`, `label`, `type` (number, text,
bool, scale, date, file), `unit` (plain label, no conversion), `min`, `max`,
`sort_order`, `archived`. A field that has entries is archived, never deleted.
Renaming and adding fields is allowed. Changing `type` is not. [ADR-3]

**Entry** (sync record). `tracker`, `recorded_at` (UTC), `tz_offset_minutes`,
`note`.

**EntryValue** (belongs to an entry). `entry`, `field`, `value_num`,
`value_text`, `value_bool`, `value_date`, `file` (nullable FK to FileObject).
Unique on `(entry, field)`. Exactly one value column is filled, and it must
match the field's type, checked in the serializer and by a CHECK constraint.

**Reminder** (sync record). `kind` (medication, routine, measurement), `title`,
`tracker` (nullable, used by measurement reminders), `days_of_week` (array),
`times` (array of local wall-clock times), `start_date`, `end_date`
(nullable), `enabled`.

**ReminderLog** (sync record). `reminder`, `scheduled_for` (UTC), `action`
(taken, skipped, snoozed, missed), `acted_at`. Unique on
`(reminder, scheduled_for)`.

**Device.** `id` (UUID), `user`, `name`, `created_at`, `last_seen_at`.

**UserSyncState.** `user` (one row per user), `counter` (last assigned
`server_seq`), `purged_up_to` (highest `server_seq` whose tombstones have been
purged).

**ProcessedOperation.** `device`, `client_op_id` (UUID), `result` (JSON),
`created_at`. Unique on `(device, client_op_id)`.

**FileObject.** `id` (UUID), `owner`, `key`, `size`, `content_type`,
`checksum`, `status` (pending, confirmed), `created_at`. Not a sync record: it
is created through the file endpoints and referenced from entry values.

**Token blacklist.** Provided by `simplejwt`'s blacklist app. [ADR-10]

### Indexes

- Every sync table: `(user, server_seq)`, used by pull
- Entry: `(user, tracker, recorded_at)`, used for listing and charts
- ReminderLog: the unique `(reminder, scheduled_for)` constraint
- ProcessedOperation: the unique `(device, client_op_id)` constraint

### Time handling

Timestamps are stored in UTC. An entry also stores `tz_offset_minutes`, so its
local time can be shown correctly after travel. Reminder times are local
wall-clock times: an 08:00 reminder stays at 08:00 when the phone changes time
zone.

## 4. Sync protocol

### Pull

`GET /api/v1/sync/pull?cursor=<n>&limit=200`

Returns every change with `server_seq` greater than the cursor, across all four
sync types, ordered by `server_seq`.

```json
{
  "changes": [
    {
      "type": "entry",
      "id": "7c1e...",
      "version": 3,
      "server_seq": 41,
      "deleted": false,
      "data": {
        "tracker_id": "a9f2...",
        "recorded_at": "2026-12-05T08:30:00Z",
        "tz_offset_minutes": 60,
        "note": "after walk",
        "values": [
          {"field_id": "b310...", "value_num": 120},
          {"field_id": "c442...", "value_num": 80}
        ]
      }
    }
  ],
  "next_cursor": 41,
  "has_more": false
}
```

The client applies all changes from a response in one local transaction, then
stores `next_cursor`. A new device starts with cursor 0. If the cursor is older
than `purged_up_to`, the server answers with the error `full_resync_required`
(HTTP 410), and the client clears its local data and pulls from 0. [ADR-9]

### Push

`POST /api/v1/sync/push`

```json
{
  "device_id": "d5e1...",
  "changes": [
    {
      "client_op_id": "f001...",
      "type": "entry",
      "op": "upsert",
      "id": "7c1e...",
      "base_version": 2,
      "data": { "...": "same shape as in pull" }
    },
    {
      "client_op_id": "f002...",
      "type": "reminder",
      "op": "delete",
      "id": "9ab3...",
      "base_version": 5
    }
  ]
}
```

For a new record, `base_version` is 0. Changes are applied in the order sent, so
the client sends a parent (a tracker) before its children (entries).

The response is always HTTP 200 for a well-formed request, with one result per
change [ADR-15]:

```json
{
  "results": [
    {"client_op_id": "f001...", "status": "applied", "version": 3, "server_seq": 52},
    {"client_op_id": "f002...", "status": "conflict", "server_record": { "...": "..." }},
    {"client_op_id": "f003...", "status": "duplicate", "original_result": { "...": "..." }},
    {"client_op_id": "f004...", "status": "invalid", "errors": { "value_num": ["Required."] }}
  ]
}
```

### How the server processes a push

All inside one database transaction:

1. Lock the user's `UserSyncState` row (`select_for_update`). Pushes from the
   same user are applied one at a time. [ADR-5] [ADR-8]
2. For each change, in order:
   1. If `(device, client_op_id)` already exists, return `duplicate` with the
      stored result.
   2. Validate the data. If it is invalid, return `invalid`.
   3. Look up the record by `id` for this user.
      - Not found: `base_version` must be 0, then create it with version 1.
      - Found: if `base_version` equals the current version, apply the change.
        Otherwise return `conflict` with the current server record. [ADR-7]
   4. On apply: increase `version`, increase the counter and store it as
      `server_seq`, save the record, and store a `ProcessedOperation`.
3. Commit. An unexpected server error rolls back the whole push, including the
   counter.

### Handling a conflict on the client

The client takes the `server_record`, stores it locally, re-applies its own
change on top of it, and pushes again with the new `base_version`. [ADR-7]

### Deletes

`op: delete` sets `deleted`, increases the version and assigns a new
`server_seq`, so other devices learn about it on their next pull. A scheduled
job purges tombstones older than 90 days and records the highest purged
sequence in `purged_up_to`. [ADR-9]

## 5. API conventions and endpoints

### Conventions

- All paths start with `/api/v1/`.
- JSON requests and responses. IDs are UUIDs. Timestamps are ISO 8601 in UTC.
- Another user's record is reported as 404, never 403, so its existence is not
  revealed.
- List endpoints use cursor pagination: `?cursor=&limit=`, returning
  `{"results": [...], "next_cursor": null}`.

### Error format

```json
{
  "error": {
    "code": "version_conflict",
    "message": "The record was changed on the server.",
    "details": {}
  }
}
```

| Status | Meaning | Example `code` |
|---|---|---|
| 400 | Validation failed | `validation_error` |
| 401 | Not logged in or token expired | `unauthorized` |
| 403 | Not allowed | `forbidden` |
| 404 | Not found, or belongs to someone else | `not_found` |
| 409 | Version conflict (outside sync push) | `version_conflict` |
| 410 | Cursor too old | `full_resync_required` |
| 429 | Too many requests | `rate_limited` |
| 503 | Database or storage unavailable | `service_unavailable` |

### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/register` | Create an account |
| POST | `/auth/login` | Get access and refresh tokens |
| POST | `/auth/refresh` | Rotate the refresh token, get a new access token |
| POST | `/auth/logout` | Blacklist the refresh token |
| POST | `/auth/delete-account` | Delete the account and all data (password required) |
| POST | `/devices` | Register a device |
| GET | `/devices` | List the user's devices |
| DELETE | `/devices/{id}` | Remove a device |
| GET | `/sync/pull` | Pull changes after a cursor |
| POST | `/sync/push` | Push a batch of changes |
| GET, POST | `/trackers`, `/entries`, `/reminders` | List and create |
| GET, PUT, DELETE | `/trackers/{id}`, `/entries/{id}`, `/reminders/{id}` | Read, update, delete |
| POST | `/files/upload-url` | Create a pending file record and a presigned upload URL |
| POST | `/files/{id}/confirm` | Confirm the upload, checking size and type |
| GET | `/files/{id}/download-url` | Create a presigned download URL |
| GET | `/health` | Health check |

The create, update and delete endpoints call the same sync service as push, so
they follow the same version rules (an update must send `base_version`).

## 6. Auth and security

- **Tokens.** Access token valid for 15 minutes, refresh token valid for 30
  days, rotated on every use and blacklisted afterwards. Reuse of a rotated
  token is treated as theft and logs the user out everywhere. [ADR-10]
- **Passwords.** Django's built-in hashing (PBKDF2) and password validators.
- **Transport.** HTTPS only. `manage.py check --deploy` is run before each
  deployment.
- **Per-user scoping.** All queries go through a shared base queryset that
  filters by the logged-in user. Every endpoint has a test proving that user A
  cannot read or change user B's data.
- **Rate limiting.** DRF throttling on login, register and refresh.
- **Logging.** Never log health values, tokens or passwords.
- **Encryption at rest.** Host disk encryption for v1. [ADR-14]
- **Files.** Presigned URLs expire after a few minutes. Size (10 MB) and type
  (images and PDF) are checked at confirmation. [ADR-11]
- **Secrets.** Environment variables, never in the repository.
- **Backups.** Scheduled `pg_dump`, and a restore is tested, not assumed.
- **Account deletion.** Requires the password again. Deletes the user's files
  from object storage, then the user, whose rows are removed by cascade. Any
  failed file deletion is retried by the cleanup job.
- **Password reset.** Not in v1. [ADR-13]

## 7. Concurrency and failure handling

### Race conditions

| Race | Fix | Test that proves it |
|---|---|---|
| Two devices edit the same record from the same version | Version check against `base_version`; the second change is a `conflict` | Two simultaneous pushes with the same `base_version`: exactly one is applied |
| Cursor gaps from out-of-order commits | Lock the user's counter row in the same transaction as the writes | Many concurrent pushes from one user, then a pull from 0: no gaps, no duplicates |
| Retried push after a lost response | `ProcessedOperation` with a unique `(device, client_op_id)` | Send the same `client_op_id` twice: state changes once, second response is `duplicate` |
| Duplicate creates | Client-generated UUID plus the primary key constraint; `IntegrityError` treated as "already exists" | Two concurrent creates with the same id: one record |
| Dose logged twice | Unique `(reminder, scheduled_for)` | Two simultaneous log requests: one row |
| Server error part-way through a push | One transaction per push | Inject a failure on the third change: nothing from the push is saved and the counter is unchanged |

All of these are covered in [ADR-8] and [ADR-15]. Each test is first written to
fail without the fix, then the fix is added.

### Failure handling

| Situation | Behavior |
|---|---|
| Database down | 503 with `service_unavailable`. The app retries with backoff; idempotency makes retrying safe |
| Push partly invalid | Valid changes apply, invalid ones are reported per change [ADR-15] |
| Upload interrupted | The file stays `pending`. A periodic job deletes pending records and their objects after a day |
| Object storage unavailable | The URL endpoints return 503. Record sync is unaffected |
| Device offline for over 90 days | Pull returns `full_resync_required`; the client resyncs from scratch [ADR-9] |
| Refresh token expired | The app asks the user to log in again. Local data is kept |

## 8. Scale estimate

Design target: 1,000 users, about 10 entries per user per day.

- **Writes:** 10,000 a day, about 0.1 per second on average. A peak 10 times
  higher is still around 1 write per second.
- **Storage:** an entry with its values is about 1 KB, so about 10 MB a day,
  or roughly 3.7 GB a year. Files would dominate this, which is why they live
  in object storage.
- **At 100,000 users** (100 times more): about 12 writes per second on
  average, which one PostgreSQL instance handles. The first bottleneck would be
  the pull query, which depends on the `(user, server_seq)` indexes. The counter
  lock is per user, so different users never block each other.

## 9. Testing plan

- **Model and serializer tests** for constraints and validation, including the
  one-value-per-field rule.
- **API tests** for every endpoint, including permission tests (user A cannot
  touch user B's data).
- **Sync scenario tests** that simulate two devices: create, edit, conflict,
  delete, retry, offline for a long time.
- **Concurrency tests** using threads and `TransactionTestCase`, run against
  PostgreSQL, one per row of the table in section 7.
- Tools: `pytest-django`. All tests run in CI. The goal is meaningful tests on
  the sync and auth code, not a coverage percentage.

## 10. Deployment and configuration

- **Local and test:** Docker Compose with three services: the Django app,
  PostgreSQL and MinIO.
- **Configuration:** environment variables, with a committed `.env.example` and
  a git-ignored `.env`. Main variables: `DJANGO_SECRET_KEY`, `DEBUG`,
  `ALLOWED_HOSTS`, `DATABASE_URL`, `S3_ENDPOINT`, `S3_ACCESS_KEY`,
  `S3_SECRET_KEY`, `S3_BUCKET`.
- **CI:** GitHub Actions running lint (`ruff`), the tests against PostgreSQL,
  and the Docker image build.
- **Migrations:** run as a separate deployment step, not on app startup.
- **Health check:** `GET /health`.
- **API docs:** OpenAPI generated with `drf-spectacular`.
- **Hosting:** a free-tier host can be added later. [ADR-16]

## 11. Open questions

These are details not yet decided. Each one that is settled should get a
decision log entry.

1. **Sync unit.** Section 3 treats a tracker with its fields, and an entry with
   its values, as one sync record each. This follows from [ADR-6] but needs its
   own decision entry.
2. **Deleting a tracker that has entries.** Cascade the delete, or only allow
   archiving it, as is already the rule for fields?
3. **Login identifier.** Email or username?
4. **ProcessedOperation retention.** How long to keep these rows before purging.
5. **Pull across four tables.** Merging by `server_seq` with a query across the
   four tables is fine at this scale. A single change-log table is the
   alternative if it becomes slow.

[ADR-1]: decisions.md#adr-1-django-and-django-rest-framework-for-the-back-end
[ADR-2]: decisions.md#adr-2-postgresql-from-day-one-not-sqlite
[ADR-3]: decisions.md#adr-3-generic-tracker-and-entry-model-not-tables-per-condition
[ADR-4]: decisions.md#adr-4-offline-first-android-app-with-a-back-end-for-sync
[ADR-5]: decisions.md#adr-5-sync-cursor-uses-a-per-user-counter-not-timestamps
[ADR-6]: decisions.md#adr-6-per-record-sync-not-per-field
[ADR-7]: decisions.md#adr-7-reject-on-version-mismatch-and-return-the-server-copy
[ADR-8]: decisions.md#adr-8-optimistic-locking-counter-row-lock-and-idempotency-keys
[ADR-9]: decisions.md#adr-9-soft-deletes-purged-after-90-days
[ADR-10]: decisions.md#adr-10-short-lived-access-tokens-with-rotating-refresh-tokens
[ADR-11]: decisions.md#adr-11-object-storage-with-presigned-urls-for-files
[ADR-12]: decisions.md#adr-12-the-phone-fires-reminders-the-server-stores-schedules
[ADR-13]: decisions.md#adr-13-password-reset-by-email-left-out-of-v1
[ADR-14]: decisions.md#adr-14-host-disk-encryption-at-rest-for-v1
[ADR-15]: decisions.md#adr-15-sync-push-reports-a-result-per-change
[ADR-16]: decisions.md#adr-16-android-only-back-end-first-portfolio-scope 