# End-to-end tests

Unit and screen tests check one layer each, with fakes. Bugs hide where the pieces meet: a screen, its ViewModel, the real repository, Firestore, the Security Rules and the Cloud Functions. End-to-end tests run the whole app on the Firebase emulators and follow a user from screen to screen. This page explains how they work and how to write a new one.

They live in `app/src/androidTest/java/com/swent/polyloop/e2e/`, one class per flow (`AppStartEndToEndTest`, `AuthEndToEndTest`, `BorrowerEndToEndTest`, `LenderEndToEndTest`, `CreateListingEndToEndTest`, `RentalFlowEndToEndTest`, `ChatEndToEndTest`, `DisputeEndToEndTest`, `OfflineEndToEndTest`, `ProfileEndToEndTest`, `WalletEndToEndTest`), all extending `EndToEndTestBase`.

## Running them

1. Build the Cloud Functions once, and again after each change to them: in `functions/`, `npm ci` then `npm run build`. The Functions emulator runs the compiled code in `functions/lib`.
2. Start the emulators from the repo root: `firebase emulators:start --only auth,firestore,storage,functions`. Without the Functions emulator, `RentalFlowEndToEndTest` fails at once.
3. Start an Android emulator: the app reaches the Firebase emulators at `10.0.2.2`, which a physical phone cannot.
4. `./gradlew connectedCheck`, or only the e2e package: `./gradlew connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.package=com.swent.polyloop.e2e`.

CI does the same in one command: `firebase emulators:exec --only auth,firestore,storage,functions "./gradlew connectedCheck"`. See "Firebase emulator" in the [README](https://github.com/SwEnt-PolyLoop/polyloop#firebase-emulator-local-testing).

## What is real and what is not

| Real | Faked or replaced |
|---|---|
| Every screen, as `PolyLoopApp` shows them | The network status (`FakeConnectivityRepository`), so a test can go offline without losing the emulators |
| Every ViewModel and repository (Auth, Firestore, Storage, Functions) | The server clock's storage (`InMemoryServerClockStore`), so no test writes to the app's real preferences |
| The Security Rules, enforced by the emulators | Links opened in other apps (Navigate): a test can pass its own `UriHandler` to `setApp` |
| The Cloud Functions, on the Functions emulator | The Geocoding API: `geocodeListingAddresses` runs but fails for lack of a key and changes nothing |

### Real Functions, or data written as an admin
Most tests open a screen in a given state: they write what a Cloud Function would have written (another user's data, an offer, a dispute, a wallet) **as an admin**, before the app shows it (`seedListing`, `seedRental`, `seedWallet`, `seedProfile`). Admin writes skip the rules, which also lets the test write data that belongs to other users. Seeded data must look exactly like what the Function writes, or the test proves nothing: use the shared field names (`RentalFields`, `WalletFields`, `RentalStatus`...) and fill every field the Function fills.

`RentalFlowEndToEndTest` goes through the real Functions instead: two accounts take turns in the app, from the request to the accepted rental (`requestRental`, `makeOffer`, `respondToOffer`), and the test checks the wallets the Functions changed. The other steps that call a Function (declining, countering, the handover scans, proposing a split...) are not covered end to end yet; they are tested in `functions/test/` on the Firestore emulator.

The Functions emulator also runs the triggers on the test data: `createWalletOnProfile` gives each new profile a wallet, which `seedWallet` replaces.

## Writing a test

```kotlin
@RunWith(AndroidJUnit4::class)
class WalletEndToEndTest : EndToEndTestBase() {

  @Test
  fun walletShowsTheBalanceAndTheHistoryNewestFirst() {
    val uid = signInWithoutTheUi()      // a verified account, signed in; the app opens on Browse
    seedWallet(uid, AVAILABLE, heldAsDeposits = DEPOSIT)  // what the Functions would have written
    setApp()                             // shows the whole app

    openFromMenu(Screen.Wallet)
    waitForText(C.Tag.wallet_available, AVAILABLE.toString())  // Firebase is slower than a fake
    ...
  }
}
```

1. **Sign in.** `signInWithoutTheUi()` when signing up is not what the test is about; otherwise go through the Sign-up screen with `email` and `PASSWORD`. When another user must act, not only own data, create them with `signUpAnotherUser` and log in as them through the app.
2. **Seed before `setApp()`** what a screen loads when it opens (Browse loads its listings once). Live screens (chat, rental, dispute) also pick up data seeded later.
3. **Navigate like a user**: the drawer (`openFromMenu`), buttons, `pressBack()`. Check where you are with `assertRoute`.
4. **Wait, do not assume.** Use `waitForTag`, `waitForText`, `waitUntilEnabled`, `pressWhenEnabled`: Firestore and the Functions take time to answer, a fake answers at once.
5. **Find nodes by test tag** (`C.Tag`), and compare text with `context.getString(R.string...)`, never a hardcoded English string.
6. **Offline**: `goOffline()` cuts Firestore off the network and tells the app it is offline; `goOnline()` undoes it.

## Rules that keep them reliable

- **Isolated runs.** Each test signs up a new account (`e2e-<random>@epfl.ch`), uses random ids for the other users (`lenderId`, `borrowerId`) and a random word in its listing titles (`titleWord`), so a search finds only its own listings. Runs never see each other's data, on a shared emulator or after a failed run.
- **Everything is cleaned up.** What the test seeds is tracked and deleted in `@After`, with the accounts, as an admin. Data the app or a Function creates (a request, a message, the handover codes) is tracked with `trackRental` / `trackDocument`, and the user's requests are looked up and deleted too, even when the test failed before knowing their ids. The cleanup has a timeout, so a lost emulator does not hang the suite, and it only runs when `FirebaseEmulator.connect()` succeeded, so it can never touch the real project.
- **Dates that always work.** `firstDay` is tomorrow at the earliest (a rental cannot start today) and is chosen so that the test's days fall in one month: the date picker shows them all, even when the test runs at the end of a month or past midnight.
- **Roles, not names.** Other users are "Lender" and "Borrower", never first names.
- **Survive activity pauses (#196).** On CI the activity is sometimes paused just after the emulator boots, and Compose then finds no screen at all ("No compose hierarchies found"). The base class redefines the actions and assertions the tests use (`performClick`, `assertIsDisplayed`, `assertTextEquals`...) to retry while there is no screen, and `assertAbsent` / `waitForNone` check absence only on a shown screen, since "no node" would otherwise pass with no screen. Use them as they are, without importing Compose's own versions in the test: the base class's members are the ones that survive a pause. A step the base class does not wrap yet goes through `whenResumed { ... }`.

## When to add one
Each new user flow gets at least one e2e test that follows the whole path, including a retry after a refusal or an error when the flow has one. Keep them few and focused on what only the whole app shows (navigation between screens, data written by one screen and read by another, a Function's answer shown on screen, offline): the details of a single screen belong in its Compose test, the logic in its ViewModel test.
