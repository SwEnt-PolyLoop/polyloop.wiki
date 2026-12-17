# Disputes

When a lender flags damage after a return, the two parties must agree on how the held deposit is split. This page explains the hard parts and the choices that are not obvious from the code. The full rules (fields, refusals, order of checks) are in "Disputes" in [ARCHITECTURE.md](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/ARCHITECTURE.md#product-rules), the screens in `docs/SCREENS.md`, and where the PolyPoints go in [Money flow](Money-flow).

## The flow

```
Handover "Flag damage" ──openDispute──▶ SETTLE ──escalateDispute / 30 days──▶ LLM_PROPOSAL ──rejectLlmProposal──▶ ADMIN_REVIEW
                                          │                                        │                                  │
                                     acceptSplit                         both acceptLlmProposal                applyAdminDecision
                                          ▼                                        ▼                                  ▼
                              agreedAt set, rental CLOSED, deposit split between the two wallets, in one transaction
```

1. **Direct settlement (`SETTLE`)**: each party proposes a split in percent (`proposeSplit`); the other accepts the latest one (`acceptSplit`) or counters. Either can escalate at any time (`escalateDispute`); after 30 days the hourly `escalateDisputes` does it (see [Scheduled jobs](Scheduled-jobs)). It is the only stage that escalates, by hand or on its own.
2. **LLM proposal (`LLM_PROPOSAL`)**: a Cloud Function sends the item and both parties' pickup and return photos to Gemini and gets a split with its reasoning. Both parties accept it, or one rejects it. If it fails, either party can try again (`retryLlmProposal`, 3 attempts in all) or reject it.
3. **Admin review (`ADMIN_REVIEW`)**: once a party rejects the LLM proposal, an admin decides the split (`applyAdminDecision`), from both parties' photos, the item and the deposit only, not from the LLM proposal, the parties' offers or the chat ([ADR 0003](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/adr/0003-admin-decides-instead-of-court.md)). The parties add nothing and wait; the decision is final. An admin cannot decide a dispute of a rental they take part in. Admins (users with the `admin` claim) find the queue under "Disputes to review" in the drawer: the Admin review screen lists the disputes waiting, oldest first, shows each one's photos and deposit, and sends the split behind a confirmation. It is disabled offline, and if another admin decided first, nothing is applied and the screen says so. On their Dispute screen, the two parties see that the dispute waits for an admin, then the admin's decision and each one's share.

## Where things live

| Layer | Files |
|---|---|
| Cloud Functions | `functions/src/dispute/`: `dispute.ts` (open, propose, accept, escalate, settle, the sweep), `disputeRules.ts` (pure rules: stages, input checks, the split), `llmProposal.ts` and `draftLlmProposal.ts` (asking the model, a trigger on the dispute), `splitAdvisor.ts` and `gemini.ts` (the model behind a seam), `adminReviews.ts` and `adminDecision.ts` (admin review: the queue an admin sees, the decision), one file per callable (`getAdminReviews.ts`, `applyAdminDecision.ts`...) |
| Data | `disputes/{rentalId}`: one dispute per rental, at the rental's id. Only Functions write it; only the two participants read it (an admin gets the disputes to decide through the `getAdminReviews` callable) |
| App | `model/dispute/DisputeRepository(Firestore)`, `ui/dispute/DisputeViewModel`, `DisputeScreen` (the two parties; its evidence card shows both parties' pickup and return photos, which `DisputeViewModel` reads through `HandoverRepository`); `ui/admin/AdminReviewViewModel`, `AdminReviewScreen` (an admin) |

## Hard parts and choices

### The app never moves the dispute itself
The app only expresses intent through callables; every change of stage, every agreement and every PolyPoint moved is written by a Function in one transaction. An agreement, an accepted LLM proposal and an admin decision all end the same way: `agreedAt` is set, the rental is `CLOSED`, a chat message is added and the deposit is split between the wallets **in the same transaction**, so a dispute can never be settled without the money moving, or the other way round.

### Races between the two phones
Both parties act on the same document, often at the same time. Three rules keep that safe:

- **Accept only what you saw.** `acceptSplit` takes the `lenderPercent` the user saw. If the latest proposal is not that one any more (the other person countered a second earlier), nothing is accepted and the call fails with `PROPOSAL_CHANGED`. Same for the LLM proposal and its attempt (`LLM_PROPOSAL_CHANGED`).
- **A lost race is not an error.** If the dispute was settled or left the stage meanwhile, the call fails with `STAGE_CHANGED`. The app shows no error: the new stage arrives through the live listener and is shown instead. Two escalations sent at once therefore never skip a stage.
- **The app reads the reason, never the message.** The Function puts the reason in `details.reason` of a `failed-precondition` error; `DisputeRepositoryFirestore` maps it to `ProposalChangedException`, `LlmProposalChangedException` or `StageChangedException`, and `DisputeViewModel` decides what to show. Messages can change; reasons are part of the contract, kept as constants on both sides (`disputeRules.ts` and `DisputeRepositoryFirestore`).

### Escalation after 30 days, even between two sweeps
`escalatesAt` is set once, when the dispute opens, and never changed. The hourly sweep escalates the disputes past that date, but a user may act in the hour between the deadline and the next run. So every callable of direct settlement checks `escalatesAt` first: if it has passed, it escalates the dispute exactly as the sweep would and fails with `STAGE_CHANGED`. The error is thrown only once the transaction has committed, because throwing inside it would undo the escalation. The user sees the dispute move on "by itself", with no error.

### The LLM behind a seam
The prompt, the answer's schema and its checks live in `llmProposalRules.ts` and do not depend on the provider. `SplitAdvisor` only sends a request and returns the answer; `gemini.ts` is the Vertex AI one, the only file that imports the Gemini SDK, and tests use a fake ([ADR 0001](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/adr/0001-gemini-through-vertex-ai.md)). The model gets each photo by its Storage path, never by its download URL, which the rules do not check. The proposal goes `PENDING` → `READY` or `FAILED`; a failure is shown to both parties, who can try again or reject.

### Whole PolyPoints, rounded the same way everywhere
A split in percent rarely gives whole PolyPoints. The borrower's share is rounded **down** and the lender gets the rest, so the two shares always add up to the deposit (50% of 33 PP: 16 PP to the borrower, 17 PP to the lender). The Functions and the app (`splitDeposit` in `DisputeViewModel.kt`, which the Admin review screen reuses) must round the same way, or a screen would promise an amount the wallet never gets. The split applies to the deposit left after late fees, which the late-fee job already paid to the lender.

### Small details that matter
- `proposals` is a list inside the dispute, oldest first. A server timestamp is not allowed inside a list, so each proposal's `createdAt` comes from the Function's clock.
- A dispute holds at most 500 proposals (`MAX_PROPOSALS`). A real negotiation never comes close; the cap stops a script or a bug from growing the document towards Firestore's 1 MiB limit, which would block every write to it.
- Proposing the split already on the table is refused, so the history never holds two identical proposals in a row.
- `openDispute` is idempotent: if the dispute already exists, the call succeeds and changes nothing, so an answer lost on the way is harmless. It is refused once the lender's "Item is fine" won the race (`RENTAL_CHANGED`), and once the lender's 48 hours after the return scan are over (#827): the rental then closes as fine, even if the hourly `closeUncheckedReturns` has not run yet.
- `agreedAt`, not `stage`, tells whether a dispute is settled: an agreement leaves `stage` where it was.
- The last stage used to be `COURT`. `renameCourtStage.ts` is a one-off script that renames the disputes stored under it to `ADMIN_REVIEW`; without it, the app refuses to read them, as it refuses an unknown stage.

### What the other person did
While the screen is open, `DisputeViewModel` compares each new version of the dispute with the last one shown and tells the user what the **other** person did: a new offer (keeping the user's own draft), an acceptance, an escalation by them or by the timer. It never announces the user's own actions, nor what was already there when the screen opened.

## Testing
- Functions, on the Firestore emulator, in `functions/test/dispute/`: `dispute.test.ts` and `disputeCallables.test.ts` (the callables, the refusals and their reasons, calls sent at once), `disputeRules.test.ts` (the pure rules, rounding included), `escalateDisputes.test.ts` (the sweep), `openDispute.test.ts`, the LLM proposal (`llmProposal*.test.ts`, `draftLlmProposal*.test.ts`, `gemini.test.ts`, with a fake model: Gemini is never called), admin review (`adminReviews.test.ts`, `adminDecision.test.ts`) and `renameCourtStage.test.ts`.
- App: `DisputeViewModelTest` and `AdminReviewViewModelTest` with `FakeDisputeRepository`, which reproduces the same refusals; `AdminReviewScreenTest` for what the admin sees; `DisputeEndToEndTest` follows a dispute from My rentals to the Dispute screen (see [End-to-end tests](End-to-end-tests)).
