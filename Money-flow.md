# Money flow of a rental

Where the PolyPoints (PP) of a rental go, step by step, and which Cloud Function moves them: the request, the negotiation, the deposit hold, the payment at pickup, late fees and lost items, and how the deposit is settled at the end.

The full specification is in [ARCHITECTURE.md, "Money (PolyPoints)"](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/ARCHITECTURE.md#product-rules) and "Technical choices"; this page is the overview.

## 1. The rules behind every step

- **Only Cloud Functions move money.** The app sends an intent (request, offer, accept, scan…) and shows the result; it never writes a wallet, a status, a deposit or a held amount, and the Firestore Security Rules refuse it if it tries. 1 PP = 1 CHF; payments and recharges are simulated.
- **One transaction per step.** Each Function reads everything it needs, checks it, then writes the rental, the wallets and their history rows in one Firestore transaction: either all of it happens, or nothing does.
- **Amounts come from the server.** The price, the deposit and the people are read from the rental, never taken from the request.
- **Every step is safe to repeat.** Each history row has a fixed id built from the rental id (e.g. `deposit_held_<rentalId>`). The Function looks for that row in the same transaction: if it exists, the step already happened, and the call succeeds without moving money again. A retry after a lost answer therefore never charges twice.
- **Broken data stops the step.** A held amount that the wallet no longer covers fails with `internal` and writes nothing, rather than creating or destroying PolyPoints.

## 2. The wallet

Each user has one wallet, `wallets/{uid}`, with three balances, and a history, `wallets/{uid}/transactions/{id}`, one signed row per movement.

| Balance | Meaning |
| --- | --- |
| `available` | What the user can spend. |
| `heldForRentals` | Rental prices held since a request was sent, until the pickup pays the lender or the request ends. |
| `heldAsDeposits` | Deposits held since an offer was accepted, until the rental is settled. |

`available + heldForRentals + heldAsDeposits` is the user's total. Every new user starts with **120 PP** (`createWalletOnProfile`, when their profile is created), and can add more on the Wallet screen (`rechargeWallet`, 1 to 99,999 PP per recharge).

## 3. The whole flow

```mermaid
sequenceDiagram
    autonumber
    actor B as Borrower
    participant F as Cloud Functions
    actor L as Lender
    B->>F: requestRental
    Note over F: price held: available → heldForRentals
    L->>F: makeOffer (deposit + addresses)
    Note over F: no money moves
    opt one counteroffer
        B->>F: respondToOffer COUNTER
        Note over F: refused above the borrower's available balance
    end
    B->>F: respondToOffer ACCEPT (or the lender, on a counteroffer)
    Note over F: deposit held: available → heldAsDeposits
    B->>F: confirmHandover PICKUP (QR scan)
    Note over F: price paid: borrower's heldForRentals → lender's available
    opt return late (scheduled job, 00:00 and 01:00 Zurich)
        F->>F: chargeLateFees, days 1 to 3
        Note over F: fees: borrower's heldAsDeposits → lender's available
    end
    L->>F: confirmHandover RETURN (QR scan)
    L->>F: confirmReturnOk ("Item is fine")
    Note over F: deposit left back: heldAsDeposits → borrower's available
```

A request can also end without a rental (declined, expired or cancelled), the lender can flag damage and open a dispute instead of "Item is fine", and an item not returned by day 4 is lost: see the steps below.

## 4. Step by step

In the tables, **P** is the rental price (price per day × days) and **D** the deposit.

### 4.1 Request: the price is held

| | |
| --- | --- |
| **Function** | `requestRental({listingId, startDate, endDate})`, callable |
| **Borrower** | `available −P`, `heldForRentals +P`; row `RENTAL_PAYMENT −P` at `rental_price_held_<rentalId>` |
| **Lender** | nothing |
| **Refused** | `INSUFFICIENT_FUNDS` if `available < P`, checked after every other refusal (dates, listing); nothing is written |

The rental is created `REQUESTED` in the same transaction. Sending the same request again returns the first rental without holding the price twice.

### 4.2 Negotiation: no money moves

| Step | Function | Rule |
| --- | --- | --- |
| Offer | `makeOffer({rentalId, deposit, pickupAddress, returnAddress})` | The lender sends a deposit (a whole amount from 1 to 99,999 PP; the item's value is suggested) and both exact addresses. |
| Counteroffer | `respondToOffer({rentalId, action: COUNTER, deposit})` | One round only: the borrower can counter the lender's offer once, and a counteroffer cannot be countered. Refused if the borrower's `available` balance does not cover it. |
| Expiry | `expireOffers`, every hour | An offer or a counteroffer expires **after 7 days** (`OFFER_LIFETIME_DAYS`) **or at midnight in Zurich at the start of the rental's first day**, whichever comes first. A counteroffer starts a new expiry. A request with no offer on its first day is declined too. |

The rental stays `REQUESTED` during the negotiation.

### 4.3 A request that ends without a rental: the price comes back

Every decline and every cancel of a request goes through the same steps (`decline()` in `functions/src/negotiation/negotiation.ts`, and `functions/src/wallet/wallet.ts`):

| Trigger | Function |
| --- | --- |
| The borrower declines the offer, or the lender the counteroffer | `respondToOffer` with `DECLINE` |
| The lender declines a request with no offer | `declineRequest` |
| An offer expires, or a request reaches its first day with no offer | `expireOffers` (hourly) |
| The lender moves the availability window so it leaves out the request's days | `declineRequestsOutsideWindow` (trigger on the listing) |
| Another request with overlapping dates (1-day buffer included) is accepted | `respondToOffer` with `ACCEPT`, in the same transaction |
| Either participant cancels the request | `cancelRental` |

| | |
| --- | --- |
| **Borrower** | `available +P`, `heldForRentals −P`; row `RENTAL_PRICE_RELEASED +P` at `rental_price_released_<rentalId>` |

The amount given back is the one that was held (read from the `rental_price_held_…` row), not recomputed. A request sent before prices were held has no such row and gives nothing back.

### 4.4 Acceptance: the deposit is held

| | |
| --- | --- |
| **Function** | `respondToOffer({rentalId, action: ACCEPT})`: the borrower accepts the lender's offer, or the lender accepts the counteroffer |
| **Borrower** | `available −D`, `heldAsDeposits +D`; row `DEPOSIT_HELD −D` at `deposit_held_<rentalId>` |
| **Refused** | insufficient funds (`failed-precondition`) if `available < D`; the rental stays `REQUESTED` and nothing else changes |

In the same transaction the rental becomes `ACCEPTED`, its dates are added to the listing's `bookedRanges`, the exact addresses are copied onto the rental, both handover QR codes are created, and every overlapping request is declined with its price given back (4.3). The borrower's own released prices count before the deposit is checked. The price **P** stays held until the pickup. `reserveDeposit` exists as a safe repeat of the hold; it never charges twice.

### 4.5 Pickup: the lender is paid

| | |
| --- | --- |
| **Function** | `confirmHandover({rentalId, phase: PICKUP, code})`: the borrower scans the lender's QR code on the pickup day |
| **Borrower** | `heldForRentals −P` (no history row: their `available` already went down at the request) |
| **Lender** | `available +P`; row `RENTAL_PAYMENT +P` at `rental_payment_<rentalId>` |

The rental becomes `ACTIVE`. A scan made offline is queued on the phone and accepted until the end of the day after the pickup day. `payLender` makes the same payment on its own, to make up one that was missed; it never pays twice.

### 4.6 Cancelling an accepted rental: everything comes back

Either participant can cancel until the day before the pickup (`cancelRental`; from the first day it is refused with `TOO_LATE`). If the item is still not back from the previous rental of the same listing on the pickup day, `autoCancelRentals` (hourly, from 12:00 in Zurich) cancels it.

| | |
| --- | --- |
| **Borrower** | the price back as in 4.3, and the deposit: `heldAsDeposits −D`, `available +D`; row `DEPOSIT_RELEASED +D` at `deposit_released_<rentalId>` |

The dates leave the listing's `bookedRanges`, and both QR codes are deleted.

**Missed pickup** (#819). An accepted rental nobody picked up is cancelled by the same hourly job from midnight at the start of the second day after its pickup day, once a pickup scanned offline can no longer sync (`cancelMissedPickups`, `rental/missedPickup.ts`). The borrower kept the days blocked, so the lender is paid the price as at pickup (4.5), and only the deposit goes back:

| | |
| --- | --- |
| **Borrower** | `heldForRentals −P`; the deposit back: `heldAsDeposits −D`, `available +D`; row `DEPOSIT_RELEASED +D` |
| **Lender** | `available +P`; row `RENTAL_PAYMENT +P` at `rental_payment_<rentalId>` |
| **Rental** | `CANCELLED` with `missedPickup: true` |

Everything comes back instead (as a normal cancel) when the item was not back from an earlier rental, when the pickup day is before 16 Dec 2026 (`MISSED_PICKUP_CHARGED_FROM`, the day the rule was deployed), or for an old request whose price was never held and that the borrower's balance does not cover.

**Early return** (#844). The lender can accept that the item comes back before the last day (`acceptEarlyReturn`). No money moves: the price of the unused days is not given back, and the deposit is settled at the return check as usual (4.9).

### 4.7 Late return: fees from the deposit

The scheduled `chargeLateFees` runs at **00:00 and 01:00 in Zurich** (the second run is a safety net). Day 1 is the day after the rental's last day; a return scanned on the last day is on time.

| | |
| --- | --- |
| **Fee per late day** | price per day **+ 2 PP** (`LATE_FEE_EXTRA`), capped at the deposit left (`D − lateFees`); no fee of 0 PP is written |
| **Borrower** | `heldAsDeposits −fee` (no row: their `available` does not change) |
| **Lender** | `available +fee`; row `LATE_FEE +fee` at `late_fee_<rentalId>_<day>`, day 1 to 3 |
| **Rental** | `OVERDUE` on day 1; its `lateFees` grows by each fee |

A run that missed a day charges it at the next run (at most 3 days in all). Each step adds a system message to the chat.

### 4.8 Lost item: the rest of the deposit goes to the lender

From **day 4**, at midnight in Zurich, the same job charges any missing fees, then:

| | |
| --- | --- |
| **Borrower** | `heldAsDeposits −rest`, where rest = `D − lateFees` (at least 0) |
| **Lender** | `available +rest`; row `DEPOSIT_FORFEITED +rest` at `deposit_forfeited_<rentalId>` (none when the rest is 0) |
| **Rental** | `LOST`; the return QR code is deleted, and a later return scan is refused |
| **Listing** | unpublished (`DRAFT`, #840), so nobody requests an item that is gone |

In all, the lender receives exactly the deposit.

### 4.9 Closing: the deposit is settled

The deposit left after late fees, `D − lateFees`, is settled by one shared step (`writeDepositSettlement` in `functions/src/wallet/wallet.ts`), inside the Function that closes the rental:

| How the rental closes | Function | Where the deposit left goes |
| --- | --- | --- |
| The lender answers "Item is fine" after the return scan | `confirmReturnOk` | All of it back to the borrower: row `DEPOSIT_RELEASED` at `deposit_released_<rentalId>` |
| The lender does not answer the return check within 48 hours of the return scan (#827) | `closeUncheckedReturns` (hourly), or `openDispute` if "Flag damage" comes after the 48 hours | All of it back to the borrower, as for "Item is fine" |
| Both agree on a split in direct settlement | `acceptSplit` | Split: the borrower's share **rounded down**, the lender gets the rest; one `DEPOSIT_SPLIT` row at `deposit_split_<rentalId>` for each side that receives PolyPoints |
| Both accept Gemini's proposed split | `acceptLlmProposal` | Split, as above |
| An admin decides the split, after the LLM proposal is rejected (admin review) | `applyAdminDecision` | Split, as above, and stores `adminDecision` on the dispute |

Example of the rounding: 50% of 33 PP gives 16 PP to the borrower and 17 PP to the lender, so the shares always add up to the deposit. The rental becomes `CLOSED`, with `closedAt` set to the server's time.

## 5. A worked example

A borrower with the starting 120 PP rents an item at 20 PP/day for 3 days (P = 60 PP); the lender offers a deposit of 50 PP, and the item comes back one day late, in good condition.

| Step | Borrower `available` | `heldForRentals` | `heldAsDeposits` | Lender `available` |
| --- | ---: | ---: | ---: | ---: |
| Start | 120 | 0 | 0 | 0 |
| Request (4.1) | 60 | 60 | 0 | 0 |
| Accept, D = 50 (4.4) | 10 | 60 | 50 | 0 |
| Pickup (4.5) | 10 | 0 | 50 | 60 |
| Day 1 late: fee 20 + 2 = 22 (4.7) | 10 | 0 | 28 | 82 |
| Return, "Item is fine" (4.9) | 38 | 0 | 0 | 82 |

The borrower paid 60 PP for the rental and 22 PP of late fees (120 − 38 = 82), which is what the lender received. With a deposit of 80 PP instead, the acceptance would have been refused: after the request, the borrower had only 60 PP available.

## 6. Where to look in the code

| Part | Files |
| --- | --- |
| Wallet steps shared by every Function (read, funds check, holds, releases, settlement) | `functions/src/wallet/wallet.ts` |
| Request, offer, counteroffer, accept, decline, expiry | `functions/src/rental/requestRental.ts`, `functions/src/negotiation/` (`negotiation.ts`, `makeOffer.ts`, `respondToOffer.ts`, `declineRequest.ts`, `expireOffers.ts`), `functions/src/shared/rentalRules.ts` |
| Pickup payment | `functions/src/handover/confirmHandover.ts`, `functions/src/wallet/payLender.ts` |
| Cancelling | `functions/src/rental/` (`cancel.ts`, `cancelRental.ts`, `autoCancel.ts`, `autoCancelRentals.ts`, `missedPickup.ts`) |
| Late fees and lost items | `functions/src/rental/` (`lateFees.ts`, `chargeLateFees.ts`, `lostItem.ts`) |
| Early return | `functions/src/handover/` (`earlyReturn.ts`, `acceptEarlyReturn.ts`) |
| Closing | `functions/src/handover/confirmReturnOk.ts`, `functions/src/handover/returnCheckDeadline.ts`, `functions/src/dispute/` (`acceptSplit.ts`, `acceptLlmProposal.ts`, `applyAdminDecision.ts`, `adminDecision.ts`) |
| Tests (Jest, on the Firestore emulator) | `functions/test/<feature>/` (mirroring `functions/src/<feature>/`, shared fixtures in `functions/test/fixtures/`) |
| The app side (read-only wallet, recharges through the Function) | `app/src/main/java/com/swent/polyloop/model/wallet/` |

---
_Page written with the help of Claude Code, from `docs/ARCHITECTURE.md` and the code in `functions/src/` on `main`, as of 10 Dec 2026, updated on 17 Dec 2026 for #819, #827, #840 and #844._
