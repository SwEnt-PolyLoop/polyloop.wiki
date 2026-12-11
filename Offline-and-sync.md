# Offline mode and sync

PolyLoop is built to stay usable on campus when the connection drops — especially in basements or garages during a pickup or return handover. This page explains what stays readable offline, how handover photos and QR scans sync later through WorkManager, why the app keeps its own server clock, and how conflicts and retries stay safe. The full specification lives in [ARCHITECTURE.md](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/ARCHITECTURE.md) and [SCREENS.md](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/SCREENS.md).

## What works offline — and what doesn't

Every screen observes network state exclusively through `ConnectivityRepository` (`ConnectivityRepositoryAndroid`, backed by Android's `ConnectivityManager`). A network only counts as online when Android has **validated** internet access, so a captive-portal Wi-Fi not yet signed in is treated as offline.

While offline, `OfflineBanner` appears at the top of every screen:

| Area | Offline behavior |
|---|---|
| **Readable from local cache** | Current rentals (`My rentals`, `Rental detail`), lent items, own listings, wallet balance and history, recent chats, and already-cached dispute state. |
| **Queued locally and synced later** | Condition photos taken on `Handover` (`HandoverPhotoWorker`) and pickup QR scans validated offline (`HandoverScanWorker`). |
| **Shown as text instead of map tiles** | Meeting points on `Listing detail` and `Rental detail` fall back to the area name / address text instead of Google Maps tiles. |
| **Visible but disabled** | Browsing new listings, publishing/editing/deleting listings, requesting dates, recharging the wallet, making payments or deposit offers, sending chat messages, dispute actions, and admin review decisions. |

### Unknown is not zero
Firestore's local cache cannot distinguish *"no data exists on the server"* from *"never loaded yet"*. Screens therefore never render an uncached offline read as `0 PP` or an empty state that looks authoritative — they show an explicit unavailable message until data has been cached or the server is reached.

## The local upload queue (WorkManager)

Condition photos and offline-verified QR scans are persisted in `HandoverUploadQueue` (`model/handover/HandoverUploadQueue.kt`), built on Android WorkManager so pending work survives app restarts and phone reboots.

```
Handover camera / QR scan
   │
   ├─ Photo ──▶ copy file to files/handover_upload_queue/ + pick lowest free slot
   │              └─▶ WorkManager job (HandoverPhotoWorker, requires network)
   │                    ├─ uploads to Cloud Storage tagged with takenAt
   │                    ├─ writes Firestore photo doc if not already present
   │                    └─ deletes local copy (or marks REFUSED if server rejects it)
   │
   └─ QR scan ─▶ unique WorkManager job per rental+phase (HandoverScanWorker, requires network)
                   └─ calls confirmHandover({rentalId, phase, code, scannedAt})
                        └─ retries on network error; stops and stores reason on refusal
```

### Key design choices

- **One independent job per photo:** photos are never chained together. If one job fails or is refused, the remaining photos still upload, and order is preserved by each photo's `takenAt` timestamp.
- **Dedicated local folder:** `addPhoto` copies each JPEG into `files/handover_upload_queue/`, isolated from the in-app camera's temporary file cleanup, and picks the lowest free slot (`0..19`) neither sent nor already queued.
- **Visible sync status:** `HandoverUploadQueue` reads pending and refused work straight from WorkManager tags (no second SQLite table to drift out of sync). `observeMyPhotos` merges server photos with queued ones, tagging each as `SENT`, `WAITING`, or `REFUSED`. `Handover` labels waiting photos **"Not synced"** and shows a refusal count; queued QR scans appear as done while waiting and surface the refusal reason if the server rejects them.
- **Idempotent retries:** `HandoverPhotoWorker` checks whether a file with the same `takenAt` metadata already exists at the slot before uploading (refusing to overwrite a different file at that slot, matching Storage Security Rules) and skips writing the Firestore document if it already exists. `HandoverScanWorker` calls `confirmHandover` with the recorded `scannedAt`; confirming an already-confirmed scan succeeds without changing state.
- **Current boundary:** mid-rental photos and offline return scans are not routed through the upload queue yet (documented under *"Not decided yet"* in `ARCHITECTURE.md`).

## `ServerClock`: trusting time offline

Handover windows ("Start Pickup", "Start Return", condition photo capture) and overdue day counters (`Day n of 3`) cannot trust the phone's wall clock, which a user can change manually.

- **`serverToday` Cloud Function:** returns `{today, now}` from the server (day in `Europe/Zurich`).
- **Anchor pair on disk:** every time `ServerClock` (`model/rental/ServerClock.kt`) reaches the server, it saves `(serverNow, SystemClock.elapsedRealtime(), bootCount)` in `server_clock.xml`. Because `elapsedRealtime()` is monotonic and cannot be edited by the user, offline time is computed as `serverNow + (elapsedRealtime() - savedElapsedRealtime)`.
- **Reboot and backup safety:** `server_clock.xml` is excluded from Android cloud backups and device transfers (`backup_rules.xml`, `data_extraction_rules.xml`). If the phone reboots (boot count changes and `elapsedRealtime()` resets to 0), the saved pair is discarded and `ServerClock` fails closed (`null`) until the server is reached again — actions stay disabled rather than falling back to the phone's clock.
- **`LocalToday` for display-only dates:** non-security UI formatting (greyed-out past dates in pickers, whether a chat timestamp needs a date) uses `LocalToday` (`ui/components/LocalToday.kt`), provided once at the root by `PolyLoopApp` via `ProvideToday`.

## Conflict resolution and slow networks

- **Server as sole authority:** every state transition and PolyPoints transfer happens inside a Firestore transaction in a Cloud Function. If two phones act concurrently (for example, both parties act on a dispute or a second admin decides first), the transaction rejects the loser with a typed `failed-precondition` reason (`STAGE_CHANGED`, `PROPOSAL_CHANGED`, `RENTAL_CHANGED`) rather than overwriting state.
- **Idempotent writes:** every money-moving or state-changing callable uses deterministic IDs (e.g., `deposit_held_<rentalId>`, `recharge_<requestId>`, `{uid}_PICKUP_{n}`) or checks current state inside its transaction, so retrying after a dropped response never double-charges or duplicates a handover.
- **Unreachable servers:** when Android reports a network but Firestore never replies, the Wallet screen and the Reviews card of a profile stop waiting after 10 seconds and show a clear retry error. The Dispute screen has no such timeout yet: opened on a dispute the phone has never read, it keeps loading until the server answers (see `docs/SCREENS.md`).

## Where things live and how they are tested

| Piece | Code | Tests |
|---|---|---|
| Network state | `model/connectivity/ConnectivityRepository(Android).kt`, `ui/components/OfflineBanner.kt` | `ConnectivityRepositoryAndroidTest`, `FakeConnectivityRepositoryTest`, `OfflineBannerAssertions` |
| Upload queue | `model/handover/HandoverUploadQueue.kt`, `HandoverPhotoWorker.kt`, `HandoverScanWorker.kt` | `HandoverUploadQueueTest`, `HandoverPhotoWorkerTest`, `HandoverScanWorkerTest` |
| Server clock | `model/rental/ServerClock.kt`, `functions/src/shared/serverToday.ts` | `ServerClockTest` |
| End-to-end | Full app against Firebase emulators | `OfflineEndToEndTest` |

---
_Page written with the help of Claude Code, from `docs/ARCHITECTURE.md`, `docs/SCREENS.md` and the code on `main`, as of 11 Dec 2026._
