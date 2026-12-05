# Decision log

Each entry records one significant decision: why it was made and what else was
considered. `design.md` describes the current system; this file explains why it
is that way. An entry is never deleted. If a decision changes, the old entry is
marked "Superseded by ADR-N" and a new entry is added.

Status values: Accepted, Superseded by ADR-N.

## Index

- [Decision log](#decision-log)
  - [Index](#index)
  - [ADR-1: Django and Django REST Framework for the back end](#adr-1-django-and-django-rest-framework-for-the-back-end)
  - [ADR-2: PostgreSQL from day one, not SQLite](#adr-2-postgresql-from-day-one-not-sqlite)
  - [ADR-3: Generic tracker and entry model, not tables per condition](#adr-3-generic-tracker-and-entry-model-not-tables-per-condition)
  - [ADR-4: Offline-first Android app with a back end for sync](#adr-4-offline-first-android-app-with-a-back-end-for-sync)
  - [ADR-5: Sync cursor uses a per-user counter, not timestamps](#adr-5-sync-cursor-uses-a-per-user-counter-not-timestamps)
  - [ADR-6: Per-record sync, not per-field](#adr-6-per-record-sync-not-per-field)
  - [ADR-7: Reject on version mismatch and return the server copy](#adr-7-reject-on-version-mismatch-and-return-the-server-copy)
  - [ADR-8: Optimistic locking, counter-row lock and idempotency keys](#adr-8-optimistic-locking-counter-row-lock-and-idempotency-keys)
  - [ADR-9: Soft deletes purged after 90 days](#adr-9-soft-deletes-purged-after-90-days)
  - [ADR-10: Short-lived access tokens with rotating refresh tokens](#adr-10-short-lived-access-tokens-with-rotating-refresh-tokens)
  - [ADR-11: Object storage with presigned URLs for files](#adr-11-object-storage-with-presigned-urls-for-files)
  - [ADR-12: The phone fires reminders; the server stores schedules](#adr-12-the-phone-fires-reminders-the-server-stores-schedules)
  - [ADR-13: Password reset by email left out of v1](#adr-13-password-reset-by-email-left-out-of-v1)
  - [ADR-14: Host disk encryption at rest for v1](#adr-14-host-disk-encryption-at-rest-for-v1)
  - [ADR-15: Sync push reports a result per change](#adr-15-sync-push-reports-a-result-per-change)
  - [ADR-16: Android-only, back end first, portfolio scope](#adr-16-android-only-back-end-first-portfolio-scope)

---

## ADR-1: Django and Django REST Framework for the back end
Date: 2026-12-05   Status: Accepted

**Context:** The back end is the main portfolio piece, and Python with Django is
a framework I want to learn and that employers ask for. I am new to back end
development, so I want a framework that provides the basics.

**Decision:** Use Django with Django REST Framework (DRF) for the API.

**Alternatives:**
- Flask: minimal and flexible, but I would have to choose and wire up the ORM,
  migrations, auth and admin myself.
- FastAPI: modern and fast, with good automatic docs, but it has no built-in ORM
  or auth, and it assumes more experience.
- Node.js with Express: very common in job listings, but I would be learning a
  new language alongside the back end concepts.

**Consequences:** The ORM, migrations, admin and auth come built in, so I can
spend time on sync and concurrency instead of plumbing. DRF adds serializers,
permissions and throttling. Django's conventions shape the project structure.

---

## ADR-2: PostgreSQL from day one, not SQLite
Date: 2026-12-05   Status: Accepted

**Context:** The sync design depends on row locking, transactions and concurrent
writers. SQLite locks the whole database file and behaves differently under
concurrency, so race conditions that exist in production would not show up in
tests.

**Decision:** Use PostgreSQL in development, tests and production.

**Alternatives:**
- SQLite in development and PostgreSQL in production: easier setup, but the
  concurrency tests would prove nothing about the real engine.
- MySQL: workable, but PostgreSQL has stronger transactional features and is the
  usual choice with Django.

**Consequences:** Docker Compose is needed even for local work. The concurrency
tests run against the same engine as production.

---

## ADR-3: Generic tracker and entry model, not tables per condition
Date: 2026-12-05   Status: Accepted

**Context:** The app is for people with different chronic conditions (for
example diabetes and sickle cell disease). I have no medical expertise in
specific conditions, so the app must not hardcode medical knowledge.

**Decision:** A Tracker defines a set of typed Fields (number, text, yes/no,
0-10 scale, date, file). An Entry records one set of values for a tracker, with
values stored in typed columns. Common trackers (glucose, blood pressure, pain,
episode) are shipped as editable seed data. No medical interpretation or alerts
in v1. Units are plain labels with no conversion.

**Alternatives:**
- A table per condition: easy to query, but it hardcodes medical knowledge and
  needs a schema change for every new condition.
- One JSON blob per entry: very flexible, but numeric values cannot be filtered
  or charted with plain SQL.

**Consequences:** Queries need joins between entries and their values. A field
that has entries cannot be deleted, only archived. Renaming a field and adding
fields are allowed, but changing a field's type is not.

---

## ADR-4: Offline-first Android app with a back end for sync
Date: 2026-12-05   Status: Accepted

**Context:** Patients need their data in poor-network emergencies, and the
project is meant to demonstrate back end skills. The first plan was a local-only
app with no server.

**Decision:** The app reads and writes a local database first. The back end is
the point of agreement between a user's devices.

**Alternatives:**
- Local-only app: works offline, but demonstrates no back end skills and a lost
  phone means lost data.
- Online-only app: simplest, but unusable without a connection.

**Consequences:** Sync, conflict handling and idempotency become part of the
system. This is the main source of complexity and also of learning value.

---

## ADR-5: Sync cursor uses a per-user counter, not timestamps
Date: 2026-12-05   Status: Accepted

**Context:** Device clocks drift, and two devices can disagree about which edit
is latest.

**Decision:** Each user has a counter row. Every write takes the next number as
its `server_seq`, assigned inside the same transaction that saves the record.
Devices pull records with `server_seq` greater than their cursor.

**Alternatives:**
- Client timestamps: broken by clock drift.
- A global database sequence: numbers can commit out of order, so a device could
  pull in between and skip a record permanently.

**Consequences:** Writes for one user are serialized, which is fine at this
scale. Different users never block each other. Pull needs an index on
`(user_id, server_seq)`.

---

## ADR-6: Per-record sync, not per-field
Date: 2026-12-05   Status: Accepted

**Context:** Health log entries are mostly written once and rarely edited from
two devices at the same time.

**Decision:** Versions and conflicts are tracked per record. A change to an
entry's values counts as a change to the entry.

**Alternatives:**
- Per-field sync: keeps both edits when two devices change different fields, but
  needs a version per field, a merge step and many more tests.

**Consequences:** If two devices edit different fields of the same entry
offline, one of the edits is rejected and has to be re-applied (see ADR-7).
Because values are stored in their own rows, per-field sync can be added later
without redesigning the schema.

---

## ADR-7: Reject on version mismatch and return the server copy
Date: 2026-12-05   Status: Accepted

**Context:** A pushed change carries the `base_version` the device last saw. If
the server's version is newer, someone else changed the record in between.

**Decision:** The server rejects that change and returns its current copy. The
client re-applies its change on top of the server copy and pushes again. In
effect this is last write wins, but explicit and visible.

**Alternatives:**
- Silent last write wins: loses edits without anyone noticing.
- Automatic merge by field: needs per-field versions (see ADR-6).
- Asking the user to resolve each conflict: too heavy for a v1 and for a
  health-tracking app used in a hurry.

**Consequences:** A conflict costs one extra round trip. The client must
implement the re-apply step.

---

## ADR-8: Optimistic locking, counter-row lock and idempotency keys
Date: 2026-12-05   Status: Accepted

**Context:** Several kinds of race conditions can corrupt or duplicate data:
two devices updating the same record, out-of-order commits breaking the cursor,
mobile retries replaying a request, duplicate creates, and double-logged doses.

**Decision:**
- Lost updates: a `version` column, with updates written as "update where id and
  version match" and zero rows updated treated as a conflict.
- Cursor gaps: lock the user's counter row (`select_for_update`) in the same
  transaction as the write.
- Retries: store `(device_id, client_op_id)` with a unique constraint and return
  the earlier result when a request is replayed.
- Duplicate creates: client-generated UUID primary keys, with `IntegrityError`
  handled as "already exists".
- Double-logged doses: a unique constraint on `(reminder_id, scheduled_for)`.
- Each push runs inside a database transaction.

**Alternatives:**
- Pessimistic locks on every record: a lock cannot be held across separate
  network requests, and it would hurt concurrency.
- Serializable isolation everywhere: correct, but needs retry logic across the
  whole code base.
- No protection: silent data loss.

**Consequences:** Every one of these fixes needs a test that reproduces the
problem first, using real concurrent requests against PostgreSQL.

---

## ADR-9: Soft deletes purged after 90 days
Date: 2026-12-05   Status: Accepted

**Context:** Other devices only find out about a deletion if the server still
has something to tell them.

**Decision:** Deleting sets a `deleted` flag (a tombstone) and the change is
synced like any other. Tombstones are purged after 90 days.

**Alternatives:**
- Hard deletes: other devices never learn, and a stale device could push the
  record back.
- Keeping tombstones forever: the tables only grow.

**Consequences:** Queries must filter out deleted rows. A device that has been
offline for more than 90 days must do a full resync instead of an incremental
pull.

---

## ADR-10: Short-lived access tokens with rotating refresh tokens
Date: 2026-12-05   Status: Accepted

**Context:** The app must keep users signed in for long periods, since nobody
should face a login screen in a crisis, without a leaked token being useful for
weeks.

**Decision:** Access token valid for 15 minutes, refresh token valid for 30
days. The refresh token is rotated on every use and the old one is blacklisted.
Logout blacklists the refresh token. Implemented with `simplejwt`.

**Alternatives:**
- Server-side sessions: need a session store and are awkward for a mobile client.
- One long-lived token: a single leak gives long access.

**Consequences:** A blacklist table is needed. Reuse of an already-rotated
refresh token signals theft and can log the user out everywhere.

---

## ADR-11: Object storage with presigned URLs for files
Date: 2026-12-05   Status: Accepted

**Context:** Users attach scans and photos to entries. Files are large compared
with records.

**Decision:** Store files in S3-compatible object storage (MinIO in
development). The API issues short-lived presigned upload and download URLs.
PostgreSQL holds only metadata (owner, key, size, checksum). Files are limited
to 10 MB, images and PDF only.

**Alternatives:**
- Files in PostgreSQL: bloats the database and its backups.
- Files streamed through Django: ties up workers on large transfers.

**Consequences:** Uploading is a two-step flow (upload, then confirm). A
periodic job removes file rows that were never confirmed. Size and type limits
must be checked at confirmation time.

---

## ADR-12: The phone fires reminders; the server stores schedules
Date: 2026-12-05   Status: Accepted

**Context:** Reminders must work with no connection and must not depend on the
server being reachable.

**Decision:** Reminder schedules and adherence logs are synced like any other
record. The phone schedules and fires the alarms locally. Server push
notifications are out of v1.

**Alternatives:**
- Server-sent push notifications: need connectivity and Google services, and
  add a whole delivery system.

**Consequences:** Alarms must be rescheduled after a reboot and after each sync.
Reliability under Doze mode and battery savers must be tested on a real device
early.

---

## ADR-13: Password reset by email left out of v1
Date: 2026-12-05   Status: Accepted

**Context:** Password reset needs an email service and extra security work, and
it adds little to what this project is meant to show.

**Decision:** Not included in v1. It is recorded as a known gap.

**Alternatives:**
- Build it with an email service: realistic, but a lot of extra work for v1.

**Consequences:** A user who forgets their password loses access to their
account. Acceptable for a portfolio project, to be revisited before any real use.

---

## ADR-14: Host disk encryption at rest for v1
Date: 2026-12-05   Status: Accepted

**Context:** Health data is sensitive, but key management for application-level
encryption is a large piece of work.

**Decision:** Rely on the hosting provider's disk encryption for v1. Do not log
health values, tokens or passwords. Field-level encryption is a stretch goal.

**Alternatives:**
- Field-level encryption in the application: stronger, but it complicates
  queries and requires key management.

**Consequences:** Anyone with database access can read the data. This is
acceptable only because the project is not for real patients (see ADR-16).

---

## ADR-15: Sync push reports a result per change
Date: 2026-12-05   Status: Accepted

**Context:** A push contains many changes. My first idea was that a batch either
applies fully or not at all, but then one stale record would block every other
change in it.

**Decision:** Conflicts and invalid changes are reported per change (`applied`,
`conflict`, `duplicate`, `invalid`) and the remaining changes still apply. Only
an unexpected server error rolls back the whole batch. The response is HTTP 200
with a result for each `client_op_id`.

**Alternatives:**
- All-or-nothing batches: one conflict blocks everything.
- One request per change: no batching benefit and many more round trips.

**Consequences:** The client must handle mixed results in one response.

---

## ADR-16: Android-only, back end first, portfolio scope
Date: 2026-12-05   Status: Accepted

**Context:** I do not have a Mac, so I cannot build for iOS. The project exists
to get a back end job and to learn for technical interviews. I am a beginner in
back end development.

**Decision:** Build the Django back end first and a native Android client
(Room for local storage) after it. Treat CareLog as a portfolio and learning
project, not a service for real patients. Build in layers: Django basics, REST,
auth, tests, sync, then files and deployment.

**Alternatives:**
- Flutter: one codebase, but its main advantage is iOS and I cannot build for
  it.
- App first, back end second: the portfolio-relevant part would come last.
- Serving real patients: would bring legal and security obligations that are too
  heavy for a solo project.

**Consequences:** The project can be finished in smaller, explainable pieces. It
must not be used for real patients' health data until a proper legal and
security review has been done.