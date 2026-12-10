# PolyLoop Team Organization
 
**Team members:** Stefan · Yacine · Alexia · Diana · Victor · David · Adrien

**The hard parts, explained:**
- [Agentic pipeline](Agentic-pipeline): the coding agents we use, where their rules live, the issue → branch → PR → review loop, how AI use is disclosed, and what a human checks before merging.
- [Money flow of a rental](Money-flow): where the PolyPoints go at each step of a rental (request, negotiation, deposit, pickup, late fees, lost items, settlement) and which Cloud Function moves them.
- [Scheduled jobs](Scheduled-jobs): the five Cloud Functions that run on a timer, the pattern they share (sweep, transaction, fixed ids) and how to add one.
- [Disputes](Disputes): how a damaged item's deposit is split, from direct settlement to Gemini's proposal and the admin's decision, and how races between the two phones are handled.
- [End-to-end tests](End-to-end-tests): how the whole app is tested on the Firebase emulators, what is real and what is seeded, and how to write a reliable test.
- [What we found difficult](What-we-found-difficult): the hardest parts of building PolyLoop as a team (Security Rules, navigation, offline and slow networks, late edge cases, flaky tests, server-side logic, working in parallel) and how we dealt with them.
 
## 1. Code Review Process
 
### What a good PR looks like
 
- **One task, one PR**: linked to its GitHub issue (`Closes #<n>`), no unrelated changes bundled in
- **Small and reviewable**: aim for under ~800 changed lines; split larger work (e.g. interface-first PR, then implementation)
- **Tests included**: the feature and its tests land in the same PR
- **CI green**: build, tests, lint and coverage checks pass before requesting review
- **Clear description**: *what* changed, *why*, how to test it, screenshots for UI changes
- **Meaningful commits**: small, frequent, with descriptive messages
- **AI use acknowledged** wherever it contributed
- Use a **Draft PR** to get early feedback on unfinished work
### Review rules
 
- At least **1 approving review** from a teammate before merging
- Reviewers are assigned when the PR is opened; first response within **24h** (weekdays)
- Read the **whole diff**; comment on design *and* implementation
- Ask questions when something is unclear; leave positive comments too
- Comments address the code, never the author; all reviews in **English**
- "LGTM" alone is only acceptable for tiny fixes
- The **author** merges once approved and CI passes, then closes the issue
Comment prefixes (use consistently):
 
| Prefix | Meaning |
|---|---|
| `Important:` | Must be addressed before merge |
| `Question:` | Needs an answer; may or may not lead to a change |
| `Suggestion:` | Optional improvement |
| `Nitpick:` | Minor style issue, author's call |
 
## 2. Merges & Conflict Protocol
 
- **Pull `main` often**: rebase/merge `main` into your branch at least daily while working
- **Announce risky changes** in the team channel *before* starting (shared files, data models, navigation, Firebase schema, Gradle config)
- **Shared interfaces first**: agree on an interface in a small PR before building on it in parallel
- **Never force-push to `main`**; `main` is branch-protected
- **Broken `main` is top priority**: whoever notices it posts in the channel immediately; the author of the breaking PR fixes or reverts
- Unresolvable disagreements go to the **SM**, who organizes a short separate discussion
### If you hit a non-trivial conflict
 
1. Don't resolve blindly; identify whose code conflicts (`git blame`)
2. Ping that person in the team channel
3. Resolve together (call / pair) if it touches logic, not just formatting
4. Re-run tests locally before pushing the resolution
## 3. Branch Naming Conventions
 
Format: `<type>/<issue-number>-<short-description>` (lowercase, kebab-case), as in [`AGENTS.md`](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/AGENTS.md). The types are those of the [Conventional Commits](https://www.conventionalcommits.org/) we use for commit messages. Delete branches after merging.
 
| Type | Use for | Example |
|---|---|---|
| `feat/` | New functionality | `feat/664-browse-distance-filter` |
| `fix/` | Fixing a bug | `fix/667-amount-error-message` |
| `refactor/` | Code restructuring, no behavior change | `refactor/154-firestore-helpers` |
| `test/` | Adding/improving tests only | `test/580-rental-flow-end-to-end` |
| `docs/` | Documentation, wiki, README | `docs/687-link-figma-m3` |
| `build/` | Build config, Gradle, the APK workflow | `build/275-maps-key-in-apk` |
| `chore/` | CI, dependencies, clean-ups | `chore/334-parallel-ci` |
 
## 4. Stand-Up Meetings
 
At least 2 stand-ups per week besides the Friday coach meeting, at least one in person. Max 15 minutes.
 
| Meeting | Day | Time | Place / Link | Format |
|---|---|---|---|---|
| Stand-up #1 | Monday | 5:00 PM | GCa2455 | In person |
| Stand-up #2 | Wednesday | 8:30 AM | Zoom | Online |
| Stand-up #3 | Thursday | 1:30 PM | Rolex Bulles | In person |
| Sprint Review / Retro / Planning | Friday | 3:00 PM | Rolex Bulles | In person |
 
Each member answers:
 
1. What did I do since the last stand-up?
2. What will I do next?
3. Is anything blocking me?
Longer discussions happen **after** the stand-up with only the people concerned. The SM takes minutes using the course template.
 
## 5. Time Budget
 
Target: ~17h/week per person (indicative split for M1/M2):
 
| Block | Hours/week |
|---|---|
| Implementation (coding, tests, reviews, estimation) | ~12h |
| Team tasks (Figma, architecture, CI, QA, SM/PO) | ~3h |
| Stand-ups & Scrum board | ~1h |
| Friday meeting with coaches | ~1h |
 
| Member | Budget/week | Known exceptions (exams, travel, ...) |
|---|---|---|
| Stefan | 17h | travelling on sprint 2|
| Yacine | 17h | wedding on sprint 1|
| Diana | 17h | |
| Alexia | 17h | |
| Victor | 17h | |
| David | 17h | |
| Adrien | 17h | |
 
Exceptions are announced at Sprint Planning at the latest, so the Sprint workload can be adjusted. Estimated vs. actual time is logged on every issue.
 
## 6. Scrum Master & Product Owner Rotation
 
- Roles rotate **every Sprint**; SM and PO are always two different people
- Rotation is shifted so that last Sprint's PO becomes the next Sprint's SM
- SM and PO remain developers, with a reduced implementation load
- Swaps are allowed if both people agree; update this table the same day
**SM:** runs stand-ups and Friday ceremonies, takes minutes, makes sure reviews happen on time, removes impediments
 
**PO:** maintains and prioritizes the Product Backlog, proposes the Sprint Goal
 
| Sprint | Week of | Scrum Master | Product Owner | Sprint Goal |
|---|---|---|---|---|
| 1 |02.10-09.10 |Victor |David | |
| 2 |09.10-16.10 |David |Diana | |
| 3 |23.10-30.10 |Diana |Alexia | |
| 4 |30.10-6.11 |Alexia |Yacine | |
| 5 |6.11-13.11 |Yacine |Adrien | |
| 6 |13.11-20.11 |Adrien |Stefan | |
| 7 |20.11-27.11|Stefan |Victor | |
| 8 |27.11-4.12|Victor|David | |
| 9 |4.12-11.12|David|Yacine| |
| 10 |11.12-18.12|Yacine|Diana| |
| 11 | | | | |
| 12 | | | | |

## 7. M1 APK

Built from the ⁠ M1 ⁠ branch by the *Build APK* workflow:
[Build APK run on M1](https://github.com/SwEnt-PolyLoop/polyloop/actions/runs/38863108610)

**M2 APK**: built on 12 Nov 2026 from the `M2` branch, i.e. `main` at commit [94bbc8e](https://github.com/SwEnt-PolyLoop/polyloop/commit/94bbc8e7f1f5e0774775fae59d526f5db0be1f17), after the last Sprint 5 merge, by the *Build APK* workflow:
[Build APK run on M2](https://github.com/SwEnt-PolyLoop/polyloop/actions/runs/43321372951) (artifact `polyloop-apk`, available until 10 Feb 2027).

Epics it shows: Profile and account (sign-up with a verified EPFL email, profile, edit profile), Listings (create with the in-app camera, Browse as a list or a map, search and filters), Rentals (request, My rentals, Rental detail), Messaging (one chat per rental, unread dot), Deposit negotiation (offer, counteroffer, accept or decline in the chat), Wallet (balance, history, 120 PP for each new user) and Disputes (direct settlement). Buttons whose feature is not built yet say "Not available yet".
 
## 8. Design and architecture (M2, M3)

Updated on 11 Nov 2026 for the M2 deadline (Fri 13 Nov, 08:45), and on 7 Dec 2026 with the M3 Figma page ([#687](https://github.com/SwEnt-PolyLoop/polyloop/issues/687)).

- **Figma "M3"** (the current design, updated with the app): [SwEnt-PolyLoop, page M3](https://www.figma.com/design/zIY3U7Iz20RxrVlxwa0fzB/SwEnt-PolyLoop?node-id=914-260). It was the page "Main", started from M2 on 25 Nov; its note "M3 · what changed" lists every change since M2.

- **Figma "M2"** (view access for the coaches): [SwEnt-PolyLoop, page M2](https://www.figma.com/design/zIY3U7Iz20RxrVlxwa0fzB/SwEnt-PolyLoop?node-id=695-114). The page "Page 1" keeps the M1 version as it was.
- **Architecture diagram** (state of `main`, dashed boxes are planned): [polyloop_architecture.png](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/architecture/polyloop_architecture.png), editable source [polyloop_architecture.svg](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/architecture/polyloop_architecture.svg), described in [docs/ARCHITECTURE.md](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/ARCHITECTURE.md).

## 9. Logo

Added on 12 Nov 2026 ([#344](https://github.com/SwEnt-PolyLoop/polyloop/issues/344)).

<img src="https://raw.githubusercontent.com/wiki/SwEnt-PolyLoop/polyloop/images/polyloop_logo.png" alt="PolyLoop logo" width="240">

- **Logo**: "PolyLoop" in ink fading to PolyLoop red (`#E00000`), the "oo" of Loop drawn as one loop, on cream (`#F6F5F1`). Full size: [polyloop_logo.png](https://raw.githubusercontent.com/wiki/SwEnt-PolyLoop/polyloop/images/polyloop_logo.png).
- **App icon**: the same logo as an adaptive icon (vector logo, cream background, and a one-colour layer for themed icons), in `app/src/main/res/drawable/ic_launcher_*.xml`. How it looks in each launcher shape:

<img src="https://raw.githubusercontent.com/wiki/SwEnt-PolyLoop/polyloop/images/app_icon_shapes.png" alt="The app icon in round, squircle and square shapes, on light and dark wallpapers, and as a themed icon" width="480">
