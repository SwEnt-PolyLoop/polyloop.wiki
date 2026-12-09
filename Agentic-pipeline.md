# Agentic pipeline

How PolyLoop is built with coding agents: which agents we use, where their rules live, how a change goes from an issue to `main`, how AI use is disclosed, and what a human must check before anything is merged.

The short version: **an agent can write the code, but a human owns it.** Every change goes through the same issue → branch → PR → review loop as hand-written code, and the same gates (CI, Sonar, one human approval).

## 1. The agents we use

| Agent | Used for | Where it runs |
| --- | --- | --- |
| **Claude Code** (Anthropic) | Writing code, tests and docs; reading CI logs; drafting issues, PR descriptions and reviews | On each developer's machine, in the repo |

The rules are written for any coding agent, not for Claude Code only (see below), so a teammate using another agent gets the same instructions.

Not to be confused with **Gemini on Vertex AI**, which is part of the product, not of the development process: a Cloud Function asks it to propose a deposit split in a dispute (see [ARCHITECTURE.md, "Vertex AI"](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/ARCHITECTURE.md#technical-choices) and [ADR 0001](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/adr/0001-gemini-through-vertex-ai.md)).

## 2. Where the agents' rules live

All of them are in the repository, reviewed in PRs like the code, so every agent and every human reads the same version.

| File | What it holds |
| --- | --- |
| [`AGENTS.md`](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/AGENTS.md) | **The rules for every agent (and human).** The app, the rules that must never be broken (money only in Cloud Functions, camera-only photos, offline mode…), the architecture rules (MVVM, no Firebase in ViewModels, one repository per feature), the definition of done, the test conventions, how to work (one issue per PR, branch and commit names, AI disclosure), and what to never do or ask first. |
| [`CLAUDE.md`](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/CLAUDE.md) | Claude Code's entry point. It holds no rules of its own: it imports `AGENTS.md`, `docs/ARCHITECTURE.md` and `docs/SCREENS.md`, so Claude Code has them before it writes a line. Edit `AGENTS.md`, never this file. |
| [`docs/ARCHITECTURE.md`](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/ARCHITECTURE.md), [`docs/SCREENS.md`](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/SCREENS.md) | **The source of truth** for the architecture, the product rules, the Firestore schema, every Cloud Function and every screen. An agent reads them before coding and updates them in the same PR when the behaviour changes. |
| [`docs/agents/issue-tracker.md`](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/agents/issue-tracker.md) | How agents use GitHub Issues through the `gh` CLI (create, read, list, sub-issues, comments, labels), and the board's rules: the fields, `Actual Time` on every closed task, and closing a user story when its last task closes. |
| [`docs/agents/domain.md`](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/docs/agents/domain.md) | How agents use the domain docs: read `GLOSSARY.md` and the ADRs first, use the glossary's terms, and flag a conflict with an ADR instead of silently overriding it. It also says where the rules of each core concept live (rental statuses, late fees, lost items, reviews, disputes). |
| [`GLOSSARY.md`](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/GLOSSARY.md), [`docs/adr/`](https://github.com/SwEnt-PolyLoop/polyloop/tree/main/docs/adr) | The project's vocabulary, and the decisions agreed by the team (one ADR per decision). |

The most important rule in `AGENTS.md` is the first one: **an agent does not make design or technical decisions on its own.** If something it needs is not in `docs/`, or the docs are ambiguous, it stops and asks. The "Not decided yet" list at the end of `ARCHITECTURE.md` names the known gaps.

## 3. The loop: issue → branch → PR → review → merge

```mermaid
flowchart LR
    I["Issue<br/>goal, acceptance criteria,<br/>estimate"] --> B["Branch<br/>type/issue-description"]
    B --> C["Commits<br/>Conventional Commits"]
    C --> L["Local checks<br/>ktfmt, check,<br/>connectedCheck"]
    L --> P["Pull request<br/>Closes #N"]
    P --> CI["CI<br/>Checks, instrumented tests,<br/>Functions, Sonar"]
    P --> R["Human review<br/>1 approval"]
    CI --> M{"CI green<br/>and approved?"}
    R --> M
    M -- yes --> MG["Author merges,<br/>issue closes"]
    M -- no --> C
```

### 3.1 Issue

- Every change starts from a GitHub issue: why, what, acceptance criteria as a checklist, and an estimate in hours in the title (e.g. "(3 hours)"). Estimated and actual time are logged on the issue.
- An agent can draft the issue, but a human checks the scope and the criteria before work starts. Changes that touch the CI, the dependencies, the Security Rules or the Firestore data model say so in the issue and are agreed with the team first.
- The agent reads the issue with `gh issue view <N>` before writing any code.

### 3.2 Branch and commits

- One branch per issue, named `<type>/<issue>-<short-description>`, e.g. `feat/664-browse-distance-filter` (types in [Home, section 3](Home#3-branch-naming-conventions)).
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `test:`, `refactor:`, `docs:`, `build:`, `chore:`, `style:`, then an imperative subject of at most 72 characters.
- Only the files changed are staged (never `git add .`), so `local.properties`, `google-services.json` and other local files are never committed.
- Small commits, one step each, so a reviewer can read the history: the coaches asked for atomic commits at M2.

### 3.3 Local checks before pushing

From the definition of done in `AGENTS.md`:

1. `./gradlew ktfmtFormat`, then `./gradlew ktfmtCheck` and `./gradlew check` (build, lint, unit tests);
2. `./gradlew connectedCheck jacocoTestReport` with an Android emulator and the Firebase emulators running (`--only auth,firestore,storage,functions`, the Functions built first), for the UI and instrumented tests;
3. for Cloud Functions, in `functions/`: `npm run lint` and `firebase emulators:exec --only firestore "npm test"`.

**All new code comes with tests.** ViewModel tests use fake repositories (`Fake<Name>Repository`), not mocks; Compose tests find nodes by the test tags in `C.Tag`; Cloud Functions tests run on the Firestore emulator and never call an external API.

### 3.4 Pull request

- One bounded, reviewable change, tied to one issue, with `Closes #<N>` in the description. If the change sprawls across unrelated files, it is split.
- The description says why, what changed, how it was tested (and what was not run locally), and has screenshots for UI changes, compared with the Figma frame.
- If the architecture or a product rule changes, `docs/ARCHITECTURE.md`, `docs/SCREENS.md`, the diagram and, if a rule changes, `AGENTS.md` are updated **in the same PR**.

### 3.5 CI

The workflow [`ci.yml`](https://github.com/SwEnt-PolyLoop/polyloop/blob/main/.github/workflows/ci.yml) runs on every PR to `main` and every push to `main`:

| Job | What it runs |
| --- | --- |
| **Checks** | `ktfmtCheck`, `assemble lint`, `check` (unit tests, Robolectric) |
| **Instrumented tests** (2 shards) | `connectedCheck` on an API 34 emulator, with the Firebase Auth, Firestore, Storage and Functions emulators running (the Functions built first) |
| **Cloud Functions** | `npm ci`, `npm run lint`, `npm run build`, and the Jest tests on the Firestore emulator |
| **CI** | Fails if Checks or the instrumented tests failed; otherwise builds the coverage report (`jacocoTestReport`) and sends it to SonarCloud |

`main` is protected: the **CI** check must pass, **one approving review** is required, a new push dismisses the approvals already given, and the rules apply to admins too. The **SonarCloud Quality Gate** must also pass: at least 80% coverage on new code and a Security rating of A. Sonar counts every changed line as new code, so a PR touches only what it needs.

When CI fails, the agent reads the logs (`gh run view --log-failed`) and fixes the cause; a test that fails because of a network problem on the runner (e.g. a dependency download) is re-run, not "fixed". Lowering a threshold, adding a Sonar exclusion, disabling a test or skipping hooks to get green is forbidden.

### 3.6 Review and merge

- At least one teammate reviews and approves; the first answer comes within 24 hours on weekdays (see [Home, section 1](Home#1-code-review-process)).
- Points about a precise line are left **inline**, on that line, with the prefixes `Important:`, `Question:`, `Suggestion:` or `Nitpick:`.
- An agent may help write a review. The human then reads every comment, keeps only those they stand behind, and posts the review from their own account, with the disclosure line (section 4).
- The **author** merges once the PR is approved and CI is green, and the issue closes through `Closes #<N>`.

## 4. How AI use is disclosed

AI use is always visible, in the code, on GitHub and in the history:

| Where | How |
| --- | --- |
| **Source files** | A first-line comment `// Made with Claude.` (a file an agent created) or `// Edited with Claude.` (a file an agent changed); `<!-- … -->` in XML and Markdown, `#` in YAML. More than 470 files in the repo carry one. |
| **GitHub texts** | Every text an agent writes or helps write on GitHub (PR descriptions, reviews and each inline comment, issues, comments) ends with one line: `🤖 Co-authored by [Claude Code](https://claude.com/claude-code)`. |
| **Commits** | `AGENTS.md` asks that commit messages carry no `Co-authored-by` or "generated with" line: AI use is disclosed by the file headers and the PR text, not by the commits. The rule is not followed everywhere yet. As of 7 Dec 2026, 11 commits on `main` carry a `Co-authored-by: Claude` trailer, 10 of them made after the rule was added on 18 Nov 2026 (#457), and some open PRs add more, which a squash merge copies onto `main`. These trailers hide nothing, since they disclose AI use too, but they break the team's rule. New commits should not add one, and reviewers check for it before merging (section 5). |

## 5. What a human must check before merging

The agent plans, acts and observes; **the human reviews the diff and owns every line they submit.** "The agent wrote it" is not a defence. Before approving or merging, check:

**Scope**
- [ ] The PR closes one issue and meets each of its acceptance criteria, and does nothing else.
- [ ] Anything that needed the team's agreement (dependencies, `ci.yml`, Security Rules, Firestore data model) was agreed, and the PR says so.

**Rules that must never be broken** (from `AGENTS.md`)
- [ ] Rental status, held amounts, deposits, wallet balances and dispute outcomes change only in Cloud Functions, never from the app, and the Security Rules still block client writes to them.
- [ ] A rental's chat and exact addresses stay visible only to its two participants, the addresses only once it is accepted.
- [ ] Photos come only from the in-app camera.
- [ ] Offline mode still works: cached data readable, actions that need a connection disabled, offline banner shown.

**Architecture**
- [ ] Each screen talks only to its own ViewModel; ViewModels use repository interfaces and never import Firebase.
- [ ] No new ViewModel or repository without the team's agreement; the table in `ARCHITECTURE.md` lists the repositories each ViewModel uses.
- [ ] User-facing text is in `strings.xml`.

**Tests**
- [ ] New code has tests, and each test checks what its name says: a test that would still pass if the feature broke proves nothing (e.g. an `assertDoesNotExist()` on a node the finder can never see).
- [ ] Fakes, not mocks, in ViewModel tests; no shared fixtures copied between test classes.

**Docs and disclosure**
- [ ] `ARCHITECTURE.md` and `SCREENS.md` describe the new behaviour, in the same PR.
- [ ] The files and the PR carry the AI disclosure (section 4).
- [ ] No commit in the PR adds a `Co-authored-by` or "generated with" line (`AGENTS.md`); if one does, the author removes it before the squash merge.
- [ ] No secret, key or local file is committed.

**Gates**
- [ ] CI is green and the Sonar Quality Gate passes.
- [ ] For UI changes, the screenshots match the Figma frames.

---
_Page written with the help of Claude Code. Sources: `AGENTS.md`, `CLAUDE.md`, `docs/agents/`, `.github/workflows/ci.yml` and the branch protection of `main`, as of 7 Dec 2026._
