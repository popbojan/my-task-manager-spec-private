# my-task-manager-spec

Shared OpenAPI contract for the Task Manager backend and frontend.

## v1.17.20

- **Breaking:** `UserDevice.androidIdHash` renamed to `androidId` (no type suffix in the name)
- Recognition key and conflict docs use `(userId, platform, androidId)`

## v1.17.19

- Optional `X-Device-Android-Id`: SHA-256 of lowercase UTF-8 Android ID as 64-char lowercase hex; Android only when available; WEB/iOS omit; never send raw Android ID
- Re-recognition key `(userId, platform, androidId)`; mismatching `deviceId` → `409 DEVICE_ALREADY_REGISTERED` with existing `deviceId` on every endpoint that accepts the header (request-otp, login-with-otp, preferences, and all recurring-task GET/POST/PATCH/DELETE); no partial changes
- Client retry: platform/model mismatch → generate and persist a new installation UUID, retry once; only `DEVICE_ALREADY_REGISTERED` → adopt the backend-returned `deviceId`, persist it, retry once
- Request OTP on that conflict: no new `UserDevice`, no persisted changes, no OTP sent; existing `deviceId` is returned in the error by design before OTP verification
- Without header, device management stays `deviceId`-based; devices without `androidId` may gain one; value is not authentication
- `UserDevice.androidId` nullable; OTP/preferences/recurring operation descriptions document the same device conflicts and distinct retry rules

## v1.17.18

- **Breaking:** Preferences request and `UserDevice` response rename daily-review fields: `notificationEnabled` / `notificationsEnabled` → `dailyReviewNotificationEnabled`, `notificationTime` → `dailyReviewNotificationTime` (old names removed)
- Recurring-task `notificationEnabled` / `notificationTime` unchanged; device scoping and WEB restrictions unchanged

## v1.17.17

- WEB does not support reminders (daily review or recurring-task): enabling a reminder or non-empty reminder time on preferences / recurring POST|PATCH → `400 WEB_REMINDERS_NOT_SUPPORTED`; entire request rejected atomically
- Omitted reminder fields, `false`, and `null` remain allowed; WEB responses return disabled reminders and null time
- Normal WEB actions stay allowed and may still enqueue outbox jobs for ANDROID/IOS targets

## v1.17.16

- Reminder command outbox: never create jobs for WEB target devices (`daily_review` or `recurring_task`); `GET` for a valid WEB device returns `200` with `[]`
- Web-app actions may still enqueue jobs for affected ANDROID/IOS targets; the target platform matters, not the requesting platform
- Keep `WEB` in `DevicePlatform` and device management

## v1.17.15

- Reminder command outbox production rules: recurring-task enable/change → `upsert`, disable → `cancel`, time-only while off → no entry; delete → `cancel` for all devices with that reminder
- `daily_review` via preferences uses the same enable/change/disable rules; language/timezone that affect active local reminders queue `upsert`; non-reminder changes produce no entry
- Coalesce one open entry per `(userId, deviceId, notificationId)` (newer change replaces `command`, bumps `revision`); domain/device/outbox atomic; ack stale revision must not drop a newer entry; no notification content in outbox

## v1.17.14

- Reminder command outbox items: required `command` (`upsert` | `cancel`) and `platform` (`DevicePlatform` from associated `UserDevice`)
- `GET /reminder-command-outbox`: require `X-Device-Id` and `X-Device-Platform`; return only this user's jobs for that device; `409 DEVICE_PLATFORM_MISMATCH` on platform conflict
- `POST /reminder-command-outbox/{id}/ack`: same device headers; body `{ "revision": 1 }`; remove only on matching revision; stale revision → `409 OUTBOX_REVISION_MISMATCH`; success or already removed → `204`; ack only after successful local execution

## v1.17.13

- Recurring tasks (`GET`/`POST`/`PATCH`/`DELETE`): same device-header rules as preferences (id/platform required; model required for ANDROID/IOS; other metadata when known)
- Writes create or update the device atomically with the task change; `GET` returns per-device reminder settings (disabled + `notificationTime` null when unset) and does not mutate devices
- Reminder settings are task+device scoped and stay as direct `notificationEnabled` / `notificationTime` on task requests/responses; shared task data stays cross-device
- `PATCH`: omitted reminder fields stay unchanged and apply only to the current device
- `DELETE`: removes the task and its reminder settings for all devices; `UserDevice` rows remain; calling device may be created; local notification removal is queued via reminder-command outbox (success confirms backend delete, not OS-side clearance)
- `400` for invalid/incomplete device headers; `409` for platform/model mismatch or daily reset; browser name/version optional (WEB when available; ANDROID/IOS need not send)

## v1.17.12

- Remove `mobileAppVersion` from `UpdateUserPreferencesRequest` and its `anyOf`; device app version is sent only via `X-App-Version`
- Remove user-level `notificationEnabled`, `notificationTime`, and `mobileAppVersion` from `User` and `UserPreferencesResponse` (reminder settings live on `UserDevice` / `device`)
- Preferences call occasions include completing or skipping onboarding / personal intro; those timestamps are sent only for that event
- `PATCH /users/me/preferences`: require `X-Device-Id` and `X-Device-Platform` on every call; allow all existing device headers; omit unknown optionals (do not send null)
- `X-Device-Model` remains formally optional; required for ANDROID/IOS via backend validation; optional for WEB
- Create or update `UserDevice` on `(userId, deviceId)` and store all transmitted header device info; omitted optionals do not overwrite
- Body `notificationEnabled` / `notificationTime` map to `UserDevice.notificationsEnabled` / `UserDevice.notificationTime`; language, timezone, and onboarding stay user-level and do not require device creation by themselves
- Device upsert and all preference changes share one transaction; platform/model conflicts reuse `409`; required body unchanged; no regular mandatory calls

## v1.17.11

- Auth OTP endpoints: optional `X-Device-OS-Name`; `UserDevice` adds nullable `osName`
- WEB may send manufacturer, model, OS name, OS version, browser name, and browser version together (all optional)
- Preferences still update only app version, OS version, and browser version for an existing device; conflicts and required body unchanged

## v1.17.10

- Auth OTP endpoints: `409` / `DEVICE_MODEL_MISMATCH` when both stored and submitted model are present and differ; missing model does not conflict; unknown stored model may be filled; no user/device changes; login does not consume OTP
- ANDROID/IOS with device headers require `X-Device-Id`, `X-Device-Platform`, and `X-Device-Model` (`400` if incomplete); WEB model stays optional; no device headers still allowed
- Client on model/platform conflict: new installation UUID, persist, retry once

## v1.17.9

- `POST /auth/request-otp` and `POST /auth/login-with-otp`: `409` / `DEVICE_PLATFORM_MISMATCH` when `(userId, deviceId)` already exists with a different platform; no user/device changes applied
- Client: generate and store a new installation UUID, retry the same request once with the new device id

## v1.17.8

- Auth (`request-otp`, `login-with-otp`): optional `X-Device-Browser-Name`, `X-Device-Browser-Version`; omitted headers do not overwrite stored values
- `PATCH /users/me/preferences`: supports `X-Device-Browser-Version` (with `X-Device-Id`) for existing devices; required preference body unchanged
- `UserDevice`: add nullable `browserName`, `browserVersion`

## v1.17.7

- `DELETE /users/me`: device headers (`X-Device-Id`, `X-Device-Platform`, …) are ignored; cascade deletion removes all user data including every device

## v1.17.6

- Auth (`request-otp`, `login-with-otp`): optional `X-Device-Manufacturer`, `X-Device-Model`, `X-Device-OS-Version`; omitted headers do not overwrite stored values
- `PATCH /users/me/preferences`: supports `X-Device-OS-Version` (with `X-Device-Id`) for existing devices; OS-version change may trigger a patch with required preference body field
- `UserDevice`: add nullable `manufacturer`, `model`, `osVersion`

## v1.17.5

- `PATCH /users/me/preferences`: no required call on every app start or foreground return; clients patch only when language, timezone, or app version changed, or on explicit profile/notification changes; unchanged values may still be sent

## v1.17.4

- `POST /auth/login-with-otp`: same optional device headers as request-otp (id+platform together); on success verifies user and that device in one transaction, creates missing device, sets `lastLoginAt`; invalid OTP changes nothing
- `POST /auth/request-otp`: creates/updates user and device; new records unverified; already verified records are not reset
- Verification flags remain internal (not in API responses); token contents unchanged; clients without device headers still supported

## v1.17.3

- `POST /auth/request-otp`: optional `X-Device-Id`, `X-Device-Platform`, `X-App-Version`; id+platform required together; upserts `UserDevice`
- `PATCH /users/me/preferences`: no device create, no platform change; optional `X-Device-Id` identifies a registered device; optional `X-App-Version` updates that device's `appVersion` only
- Body `mobileAppVersion` kept for older clients (`User.mobileAppVersion` only); new clients send device version via header; omitted versions do not overwrite stored values
- Mark `User.mobileAppVersion` as deprecated; prefer `UserDevice.appVersion` via `X-App-Version`
- Remove `webLastLoginAt` from preferences request (breaking for clients that still send it); login time only on successful OTP login
- Language, timezone, notifications, onboarding, focus fields, and `webLastSeenAt` activity tracking unchanged

## v1.17.2

- Add read-only `GET /reminder-command-outbox` for open reminder commands of the authenticated user and required `X-Device-Id` device; does not modify entries
- Response is an array of `ReminderCommandOutboxItem` (`id`, `userId`, `deviceId`, `reminderType`, `taskId`, `notificationId`, `revision`); empty `[]` when none, or when the device id is unknown/unassigned
- `reminderType`: `daily_review` (Today reminder, `taskId` null) | `recurring_task` (`taskId` = task id); enforced via schema `oneOf`
- `revision` is the entry version at fetch time
- Errors: `400` missing/blank device id, `401` unauthorized, `500` server error

## v1.17.1

- Restrict device registration/update and internal `lastSeenAt` refresh to `PATCH /users/me/preferences`; `GET /users/me` is read-only device lookup (no upsert, no `lastSeenAt`)
- Require a non-empty preferences JSON body (reject missing/`null`/`{}`); at least one known preference field via `anyOf`/`required`; unknown keys rejected; individual fields stay optional for existing clients
- Clients should send all values they can on app start / foreground return (language, timezone, and on mobile `mobileAppVersion`) even when unchanged; login/onboarding timestamps only on those events
- Other stored preference/device values update only on actual change; preference-only calls without device headers still supported
- `device` on GET is `null` without device headers or when no matching device is registered
- Align `openapi.yaml` / `package.json` version fields with tag `v1.17.1`

## v1.17.0

- Add optional device headers on `GET /users/me` and `PATCH /users/me/preferences`: `X-Device-Id`, `X-Device-Platform` (`WEB` | `ANDROID` | `IOS`), `X-App-Version`
- When any device header is sent, `X-Device-Id` and `X-Device-Platform` are required together; `X-App-Version` stays optional; upserts the associated `UserDevice`
- Omitting `X-App-Version` keeps a stored `UserDevice.appVersion`; a new device without it has `appVersion: null`
- Body `mobileAppVersion` updates only `User.mobileAppVersion` (returned on `User`, not on `UserPreferencesResponse`); header `X-App-Version` updates only `UserDevice.appVersion`; no cross-overwrite
- Extend `User` and `UserPreferencesResponse` with nullable `device` (`deviceId`, `platform`, `appVersion`, `notificationsEnabled`, `notificationTime`); `device` is `null` without device headers
- `UserDevice.notificationsEnabled` is a per-device notification preference (not OS permission); `null` reserved for later inheritance of the global user setting; current notification behavior unchanged
- Auth, tokens, and OTP login unchanged; `deviceId` is not placed in the token; no internal device ids/timestamps exposed; no reminder outbox

## v1.16.0

- Add global daily Today-board reminder preferences on the user: `notificationEnabled` (default `true`) and `notificationTime` (default `20:00`, `HH:mm` in the user's IANA timezone)
- Returned on `User` (`GET /users/me`) and `UserPreferencesResponse`; writable via `PATCH /users/me/preferences`
- Independent of per-recurring-task reminders; time is always set and editable while the switch is off so the user can prepare a time and enable later

## v1.15.0

- Raise daily history note limit from 2000 to 10000 Unicode code points (`PutHistoryNoteRequest`, `HistoryNoteResponse`, `HistoryDay.note`, `PUT /history/{date}/note`)

## v1.14.0

- When a new local calendar day has begun but the recurring-task daily reset has not yet run (cron delay or failure), every recurring-task mutating operation and every history write operation rejects with `409` / `DAILY_RESET_REQUIRED`; clients must reload and retry
- Mutating: `POST|PATCH|DELETE /recurring-tasks`, `POST /history/yesterday/repair`, `PUT|DELETE /history/{date}/note`
- Related GETs (`GET /recurring-tasks`, `GET /recurring-tasks/{id}`, `GET /recurring-task-progress`, `GET /history`) always perform a pending manual reset when due, then return the current day state (no error)

## v1.13.0

- Change recurring-task daily reset from 00:05 to 00:00 local time in the user's configured IANA timezone (`IanaTimezone`, `lastResetAt`, `nextResetAt`, history day finalization)

## v1.12.3

- Add nullable `mobileAppVersion` on `User` (`GET /users/me`) — last version reported by the mobile app; still writable via `PATCH /users/me/preferences` (not returned on `UserPreferencesResponse`)

## v1.12.2

- No API changes; semver bump for web client release (history repair UI)

## v1.12.1

- Add `POST /history/yesterday/repair` to retroactively fix **yesterday's** finalized **missed** day (e.g. 6/7); response is the updated `HistoryDay` only (progress via `GET /recurring-task-progress`)
- No `{date}` path parameter — the backend selects the previous calendar day in the user's IANA timezone
- Add `HistoryDay.repairedAt`

## v1.11.1

- Clarify recurring-task `notificationTime`: may stay set when `notificationEnabled` is false so the user's last chosen reminder time is preserved (Create, Update, and `RecurringTask` response)

## v1.11.0

- Add `notificationEnabled` and `notificationTime` on `RecurringTask` (daily reminder preference per task)
- Support both fields on `CreateRecurringTaskRequest` and `UpdateRecurringTaskRequest`
- `notificationTime` is local `HH:mm` in the user's IANA timezone; non-null when reminders are enabled

## v1.10.4

- Change default `Language` in the OpenAPI schema from `de` to `en` (example and default)

## v1.10.3

- Add write-only `webLastLoginAt` and `webLastSeenAt` on `PATCH /users/me/preferences` for web-app tracing (UTC instants; not returned in API responses)

## v1.10.2

- Add `personalFocusTaskName` and `personalFocusMotivation` on `User` and `UserPreferencesResponse` (nullable until set via personal intro)
- Allow updating both fields via `PATCH /users/me/preferences`

## v1.10.1

- Add optional `mobileAppVersion` on `PATCH /users/me/preferences` (write-only; mobile reports installed version, not returned in API responses)

## v1.10.0

- Remove `User.isNewUser` (deprecated onboarding flag)
- Add nullable onboarding timestamps on `User`: `personalIntroSeenAt`, `mobileOnboardingSeenAt`, `webOnboardingSeenAt` (`GET /users/me`)
- Allow setting onboarding timestamps via `PATCH /users/me/preferences`; include them in `UserPreferencesResponse`

## v1.9.3

- Add `currentLevel` to `HistoryDay` (snapshot of global mastery level after each evaluated calendar day; nullable for `unknown` and `server_skipped`; range 1–24)

## v1.9.2

- Add `currentStreak` to `HistoryDay` (snapshot of global recurring-task streak after each evaluated calendar day; nullable for `unknown` and `server_skipped`)

## v1.9.1

- Add `server_skipped` to `HistoryDayStatus` for history days the backend did not finalize or evaluate under normal daily rules

## v1.9.0

- Add `GET /history?month=YYYY-MM` for monthly recurring-task daily history and notes (board tasks excluded; days ordered by date ascending)
- Add `PUT /history/{date}/note` to create or replace a daily note (1–2000 Unicode code points, non-blank after trim)
- Add `DELETE /history/{date}/note` to remove a note without changing daily task results (`204` even when absent)
- Add schemas `HistoryDayStatus`, `HistoryDay`, `HistoryResponse`, `PutHistoryNoteRequest`, and `HistoryNoteResponse`
- Document day statuses (`in_progress`, `success`, `missed`, `no_tasks`, `unknown`), provisional current-day results, and alignment with existing recurring-task progress and local reset rules

## v1.7.1

- Clarify `DELETE /users/me` subscription blocking: only running subscriptions block deletion; subscriptions already set to cancel at period end do not block

## v1.7.0

- Add `DELETE /users/me` to permanently delete the authenticated user's account and associated application data
- Account deletion requires recent OTP re-authentication (`403`, code `REAUTHENTICATION_REQUIRED`)
- Pre-deletion subscription checks against fresh provider data; running subscriptions must be canceled first (`409`, `AccountDeletionBlockedError` with `blockingSubscriptions` and per-provider `cancellationAction`)
- `503` with code `SUBSCRIPTION_VERIFICATION_UNAVAILABLE` when subscription status cannot be verified (no data deleted)
- Successful deletion returns `204`, revokes sessions, clears the refresh-token cookie, and queues durable provider cleanup
- Add schemas `AccountDeletionBlockingSubscription` and `AccountDeletionBlockedError`
- Extend `ErrorResponse` with optional machine-readable `code` field

## v1.6.0

- Centralize timezone as a user preference: only `PATCH /users/me/preferences` may update the persisted timezone
- `GET /users/me` returns the stored IANA timezone on the `User` response
- `UpdateUserPreferencesRequest.timezone` remains optional (at least one of `language` or `timezone` required)
- Add `minLength: 1` on `IanaTimezone`; semantic IANA validation deferred to backend implementation
