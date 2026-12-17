# Scheduled jobs

Some changes happen with nobody pressing a button: an account is never verified, an offer is never answered, a dispute is never settled, an item never comes back. Six Cloud Functions run on a timer to finish that work. This page explains the pattern they share and why, so that a new job follows it. The exact rules of each job are in [ARCHITECTURE.md](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/ARCHITECTURE.md#technical-choices); where the PolyPoints go (late fees, lost items, offers that expire) is in [Money flow](Money-flow).

## The six jobs

| Job | When (Zurich time) | What it does | Code (`functions/src/`) |
|---|---|---|---|
| `deleteExpiredSignUpsEvery5Minutes` | every 5 minutes | Deletes the Auth accounts not verified in time | `profile/deleteExpiredSignUps.ts`, `profile/expiredSignUps.ts` |
| `expireOffers` | every hour | Declines the rentals whose offer expired, and the requests with no offer on their first day; gives the held price back | `negotiation/expireOffers.ts`, `negotiation/negotiation.ts` |
| `autoCancelRentals` | every hour | From noon on the pickup day, cancels an accepted rental whose item is not back from the previous rental, and gives the price and the deposit back; then cancels the **missed pickups** (an accepted rental nobody picked up, from the second day after its pickup day), pays the lender the rental price and gives the deposit back (#819) | `rental/autoCancelRentals.ts`, `rental/autoCancel.ts` |
| `closeUncheckedReturns` | every hour | Closes a returned rental whose lender has not answered the return check within 48 hours of the return scan, as if they had answered "Item is fine": the deposit, less late fees, goes back to the borrower (#827) | `handover/closeUncheckedReturnsJob.ts`, `handover/returnCheckDeadline.ts` |
| `escalateDisputes` | every hour | Moves a dispute still in direct settlement after 30 days to the LLM proposal (see [Disputes](Disputes)) | `dispute/escalateDisputes.ts`, `dispute/dispute.ts` |
| `chargeLateFees` | 00:00 and 01:00 | Marks late rentals overdue, charges one fee per late day, and from late day 4 marks the item lost | `rental/chargeLateFees.ts`, `rental/lateFees.ts`, `rental/lostItem.ts` |

## The pattern: three layers

Every job that changes Firestore is built the same way:

1. **The `onSchedule` wrapper** (a few lines): calls the sweep with `getFirestore()` and `new Date()`, then logs how many documents it changed and how many failed. No logic of its own. `expireOffers` runs its two sweeps side by side (`runExpirySweeps`), so one failed query does not stop the other.
2. **The sweep** (`chargeOverdueRentals`, `escalateOverdueDisputes`, `expireOverdueOffers` and `expireUnansweredRequests`, `autoCancelBlockedRentals` and `cancelMissedPickups`, `closeUncheckedReturns`): one query, a filter in the code, then `runSweep` (`shared/sweep.ts`) on the documents found.
3. **The per-document step** (`chargeRentalLateFees`, `escalateIfOverdue`, `expireOffer`, `expireRequest`, `autoCancelRental`, `cancelMissedPickup`, `closeUncheckedReturn`): one transaction that reads the document again, checks it again and writes. It returns `true` if it changed something.

`now` and the per-document step are parameters of the sweep, so a test sets the time it needs and can pass a step that fails, without waiting for a real schedule.

The exception is `deleteExpiredSignUpsEvery5Minutes`: it deletes Firebase Auth accounts, not Firestore documents, so it has no transaction and does not use `runSweep`. Its wrapper still only calls the logic (`deleteExpiredSignUps`, with the time as a parameter) and logs the counts.

## Why it is built this way

### One failure never stops the others
`runSweep` handles every document with `Promise.allSettled`. A document that fails (broken data, a transaction conflict) is logged with its id and counted as failed; the others go on, and the next run retries it. Broken data is thrown as `internal` on purpose, so it shows in the logs at every run instead of being skipped silently. For that, the sweep's filter keeps a document whose date is broken (`chargeOverdueRentals` keeps an invalid `endDate`), so it counts as failed instead of vanishing from the results.

### Check again inside the transaction
The query result can be old by the time a document is handled: the borrower may have scanned the return, a party may have agreed in the dispute. So the per-document step reads the document again in its transaction and does nothing if the condition no longer holds. The query only narrows the work down; the transaction decides.

### Queries on one field, so no composite index
Each sweep queries a single field (`status in [ACTIVE, OVERDUE]`, `status == ACCEPTED`, `escalatesAt <=`, `offer.expiresAt <=`...) and checks the dates in the code. A query with `status ==` and a date range would need a composite index, created and deployed by hand for each project and emulator. The cost is a few more documents read, which is fine at our size; the sweeps use `.select(...)` to read only the fields the filter needs.

### Idempotent: running twice changes nothing
A job may run twice for the same work: the 1 a.m. second chance after a midnight run that half failed, or two runs overlapping. (No job sets `retryConfig`, so Cloud Scheduler itself does not retry a failed run.) Two ideas make a second run harmless:

- **The job moves the document out of the status it queries**: `ACCEPTED` → `CANCELLED`, `RETURNED` → `CLOSED`, `OVERDUE` → `LOST`, `SETTLE` → `LLM_PROPOSAL`. The next run does not find it any more.
- **Every write that moves money has a fixed id**, looked for in the same transaction: a late fee is the lender's history row `late_fee_<rentalId>_<day>`, the rest of the deposit of a lost item `deposit_forfeited_<rentalId>`. If the row exists, that money already moved.

Decide from the row itself, never from a running total: the row *is* the payment, so checking it can never disagree with the money moved, and it says which day was paid. The rental's `lateFees` total is kept, but only to cap the next fee at the deposit left.

### A missed run catches up
A job never relies on running at an exact time. `chargeLateFees` charges every late day due and not paid yet, not only today's, all in one transaction: if the job was down for days, the next run charges the missing fees first and then marks the item lost, all or nothing. `autoCancelRentals` also cancels a rental whose pickup day is already past.

### Days are Zurich days
Rental dates are `YYYY-MM-DD` strings in Zurich time. A job converts `now` with `zurichDay` (`shared/serverToday.ts`) before comparing, never with the server's UTC date. Every schedule has `timeZone: "Europe/Zurich"`, so "midnight" follows daylight saving time.

### Chat messages written by a job
A job that changes a rental adds a `SYSTEM` message, seen by nobody. Messages written in one transaction share their `sentAt`, so they get fixed ids that sort in the right order: `late_0_overdue`, `late_1_fee` to `late_3_fee`, `late_4_lost`, `late_5_forfeit`.

## Two choices worth knowing

### Late fees at midnight and 1 a.m., not every hour
A new late day starts at midnight, so that is when its fee is due; an hourly run would only repeat a run with nothing to do. The 1 a.m. run is a second chance if the midnight one failed. The known cost: a day is charged only if the item is still not back when a run succeeds, so if the midnight run fails, a return scanned before 1 a.m. escapes that day's fee. We accept it rather than charging from the return scan.

### Auto-cancel from noon, sharing its steps with `cancelRental`
`autoCancelRentals` waits until 12:00 in Zurich on the pickup day (`AUTO_CANCEL_HOUR`), so a return scanned in the morning still has time to unblock the rental. It runs on the pickup day, when `cancelRental` itself refuses (`TOO_LATE`), so both use the same shared steps of `rental/cancel.ts`, which have no day check: the two always write exactly the same cancel, and give the price and the deposit back the same way.

## Testing a job

The tests run on the Firestore emulator, in `functions/test/`: `rental/lateFees.test.ts`, `rental/lostItem.test.ts` (shared fixtures in `fixtures/lateFeeFixtures.ts`), `rental/autoCancel.test.ts`, `rental/missedPickup.test.ts`, `handover/returnCheckDeadline.test.ts`, `negotiation/expireOffers.test.ts`, `dispute/escalateDisputes.test.ts`, `profile/expiredSignUps.test.ts`. Run them in `functions/` with `firebase emulators:exec --only firestore "npm test"`, as CI does.

Each job tests at least:
- the day before: nothing happens;
- the day it is due, in winter and in summer time;
- a run repeated, and two runs at once: the change happens once, the money moves once;
- one broken document among good ones: it fails and writes nothing, the others go through;
- nothing to do: no write at all.

## Adding a job

1. Put the sweep and the per-document step in one file, with `now` as a parameter, and the `onSchedule` wrapper in another; export the wrapper from `index.ts`.
2. Query one field; check the rest in the code, and again in the transaction.
3. Make the job leave the status it queries, or give every money row and chat message a fixed id read in the transaction.
4. Use `runSweep`, and throw `internal` for broken data.
5. Put any new limit (days, hours, amounts) in its shared home (`shared/rentalRules.ts`, or the file of the feature), never as a local constant.
6. Test the cases above, in `functions/test/<feature>/<thing>.test.ts`.
7. Add the job to the "Scheduled jobs" row of `docs/ARCHITECTURE.md`, to the architecture diagram and to the table on this page.

## Not decided yet

These cases are open in [ARCHITECTURE.md, "Not decided yet"](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/ARCHITECTURE.md#not-decided-yet--ask-before-implementing). Ask the team before building on them.

- **A return scanned offline**: today no return scan is queued, so the server sees it when it happens. Once it is, a return scanned on time but synced after midnight would be charged a late day.
- **A lost item that comes back** stays `LOST`, and the deposit stays with the lender.
- **The listing of a lost item** is unpublished when the item is lost (#840). If the lender publishes it again, `autoCancelRentals` still counts the `LOST` rental as an item not back and cancels each later rental of it on its pickup day: for now they need a new listing.
- **A missed pickup the lender caused**: the server cannot tell who did not show up, so the lender is paid all the same, and the borrower can neither cancel on the pickup day nor open a dispute.
