These are the parts of PolyLoop that cost us the most time and coordination, and how we dealt with them.

## Firebase Security Rules

None of us had written access rules for a real database before. Until the rules went in, the app and the tests could write anything to Firestore and Storage. Once the rules were on, most of the existing tests failed: they wrote data the rules now refused, or they didn't use a verified `@epfl.ch` account. Every feature's tests were affected, so no single person could fix it. We held a dedicated team meeting and agreed on three things:
- run every test on the emulators with the real rules;
- give the tests verified accounts;
- add rules tests with every rule change.

The rules then grew with the app. They can't loop over a list or count documents, so some limits had to be designed around them. For example, the cap on condition photos is built into each photo's id.

## Navigation that a screen has to know about

The navigation drawer and the top bar live outside the screens, in `PolyLoopApp`. That's simple until a screen needs a say in leaving. Create listing and Edit profile must ask before throwing away what the user typed, but the drawer and the profile button navigate without the screen knowing.

We added one shared `LeaveGuard`. The drawer and the top bar ask it to navigate, and a screen with unsaved changes can catch that request and ask the user first. Back is handled by the screen itself, so both paths had to show the same dialog.

## Offline and slow networks

Offline mode is part of the product. Rentals, the wallet and recent chats stay readable, and photos and QR scans taken offline are sent later. The plain "no connection" case wasn't the hard part. Everything in between was:
- **Unknown is not zero.** Firestore's cache can't tell "nothing stored" from "nothing loaded yet", so a fresh install opened offline would show an empty wallet. The app had to show "unavailable" instead of 0 PP or an empty list.
- **Online but unreachable.** On a captive-portal Wi-Fi the phone says it's online, but the server never answers. Screens now stop waiting after a few seconds and tell the user.
- **Actions cut off midway.** If the server confirms a save late, or never, what the user made must not be lost. Sending it again must not apply it twice.
- **The phone's clock can't be trusted.** Pickup and return days come from the server's clock. Offline, the app works them out from the last server time it saw.

## Edge cases found late

Many edge cases only appeared once features met each other or ran on a real phone:
- a title with no length limit;
- a price per day higher than the item's value;
- a listing deleted while someone was requesting it;
- a late return after the last booked day.

Each one meant going back to code that was already merged. We started writing edge cases into the issue's acceptance criteria and into `ARCHITECTURE.md` before coding, and testing the APK on a phone before each milestone.

## Flaky tests

With emulators, Cloud Functions triggers and two CI shards, some tests passed or failed on timing alone. The causes were waiting a fixed delay for a trigger, reading today's date, and the emulator starting slowly. A flaky test blocks everyone's merge, so each one was worth tracking down. What worked:
- never read the real clock in tests; pass a fixed date instead;
- wait for a condition rather than a fixed delay;
- retry only the emulator's startup check, rather than whole tests.

## Keeping the server in charge

Anything that moves money or changes a rental's status runs only in Cloud Functions. The app only says what the user wants. This stops a modified app from cheating, but it has two costs:
- every feature is split in two, a Function and the app, and each part is tested on its own;
- every Function must be safe to call twice, because an answer can be lost on the way back.

## Working in parallel

Seven people changed the same app every week, which meant three things:
- big features had to be split into sub-issues small enough to review and merge on their own;
- decisions that affected others were agreed before coding;
- PRs that depended on each other had to wait for one another.

Keeping `ARCHITECTURE.md` and `SCREENS.md` up to date in every PR is what let us, and our coding agents, work on parts we hadn't written.

---
_Page written with the help of Claude Code, from the team's notes and the code on `main`, as of 11 Dec 2026._
