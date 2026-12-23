# Generic CBT Wireframes (Framework-Agnostic & Domain-Agnostic)

Use these layout blueprints in any frontend stack (React, Vue, Svelte, Blade, Jinja, HTMX, Angular, Flutter Web, or plain HTML/CSS). Replace `<placeholders>` with the user's `ExamBlueprint` values.

---

## 1. End-to-End User Flow

```mermaid
flowchart LR
    L["Landing / Exam Info"] --> A["Auth (Sign in / Register)"]
    A --> D["Participant Dashboard"]
    D -->|Unfinished attempt| E["Active Exam Desk"]
    D -->|Free quota or credit| G["Pre-Exam Rules Dialog"]
    D -->|No quota & no credit| O["Order / Access Request"]
    O -->|Verified| D
    G -->|Confirm Start| E
    E -->|Optional Media Gate| E
    E -->|Server Advance Section| E
    E -->|Submit or Deadline| R["Results & Answer Review"]
    R --> D
    A -->|Admin account| AD["Admin Console (Interactive Sidebar)"]
```

---

## 2. Screen 1: Landing Page

### Desktop (`>= 960px`)

```text
+-----------------------------------------------------------------------------+
| [BrandLogo]                                       [Exam Guide]   [Sign in]  |
+-----------------------------------------------------------------------------+
|                                                                             |
|  H1: Practice for <Exam Title> under real timing.   +---------------------+ |
|  One direct sentence stating total items, clock,    | EXAM FORMAT         | |
|  and free starter access.                           | <N> Qs · <M> min    | |
|                                                     | 01 <Sec 1> (<n1> Q) | |
|  [ Create free account ]   [ Sign in ]              | 02 <Sec 2> (<n2> Q) | |
|                                                     | 03 <Sec 3> (<n3> Q) | |
|                                                     +---------------------+ |
+-----------------------------------------------------------------------------+
|  3 COMPACT PROOF BLOCKS (grid 3 cols):                                      |
|  [Server-Synced Clock]   [Auto-Save & Resume]   [Full Answer Review]        |
+-----------------------------------------------------------------------------+
```

### Mobile (`320px - 767px`)

```text
+-----------------------------------+
| [Brand]       [Guide]   [Sign in] |
+-----------------------------------+
| H1: Practice for <Exam Title>...  |
| Concise 2-line subtitle.          |
| [     Create free account     ]   |
| [           Sign in           ]   |
| +-------------------------------+ |
| | EXAM FORMAT (<N> Qs · <M> m)  | |
| | 01 <Sec 1> ...                | |
| +-------------------------------+ |
+-----------------------------------+
```

**Antislop Notes:** No fake testimonials, no hero bloat, no decorative icon soup. Keep primary CTA above the fold on `375x812` and `1366x768`.

---

## 3. Screen 2: Participant Dashboard (Action-First)

```text
+-----------------------------------------------------------------------------+
| [Brand]         [Dashboard] [History] [Profile]       [Admin*]   [Sign out] |
+-----------------------------------------------------------------------------+
| PRIMARY ACTION PANEL (exactly 1 dominant CTA derived from server state)     |
|  * Active attempt:  "Exam in progress · 01:12:40 left"      [Continue exam] |
|  * Free quota > 0:  "<x> free practice attempts left"      [Start practice] |
|  * Credit > 0:      "<c> verified tryout credit ready"       [Start tryout] |
|  * Order pending:   "Order #<id> waiting verification"       [Check status] |
|  * Locked:          "Request tryout credit (<price>)"        [Order tryout] |
+-----------------------------------------------------------------------------+
| METRIC STRIP (4 cards desktop / 2x2 mobile):                                |
| [Free Runs: x/y]   [Credits: c]   [Completed: k]   [Target: <goal>]         |
+-----------------------------------------------------------------------------+
| RECENT ATTEMPTS (click row -> Review) | ORDERS & ACCESS STATUS              |
|  Tryout   · Score 84% · 22 Dec  [View]|  #<id> · Approved · 22 Dec          |
|  Practice · Score 72% · 20 Dec  [View]|  #<id> · Pending  · 23 Dec          |
+-----------------------------------------------------------------------------+
```

**Pre-Exam Confirmation Dialog (`<dialog>`):**
- Title: `Start <Practice | Tryout>?`
- Bullet facts (3 lines max): total time (`<M> min`), server clock keeps running on disconnect, section lock rule, and quota/credit deduction rule.
- Actions: `[Start now]` (primary) and `[Cancel]` (outline).

---

## 4. Screen 3: Active Exam Desk + Section Navigator

### Desktop (`>= 1024px`)

```text
+-----------------------------------------------------------------------------+
| <Kind> · Section 1 of <S>             [Clock 01:42:18] [Saved]   [Exit]     |
| H1: <Current Section Name>                                                  |
| Stepper (read-only when locked): (1 Active) -> (2 Pending) -> (3 Pending)   |
+-----------------------------------------------------------------------------+
| MAIN QUESTION DESK (~68%)                  | SECTION NAVIGATOR (~32%)       |
| +----------------------------------------+ | +----------------------------+ |
| | Question 4 of 50   Overall #4 / 140    | | | <Section> Navigator        | |
| |                              [ Flag ]  | | | 3/50 answered · 1 flagged  | |
| +----------------------------------------+ | | [====--------------]       | |
| | [CASE A: Gated Media Unplayed]         | | |                            | |
| |  Directions Card:                      | | | [ 1*][ 2*][ 3*][ 4!][ 5 ]  | |
| |  Part label · Item cue                 | | | [ 6 ][ 7 ][ 8 ][ 9 ][10 ]  | |
| |  Short listening/media instructions    | | | ...                        | |
| |  Limit: max <k> plays. Choices unlock  | | |                            | |
| |  when playback starts.                 | | | [ First unanswered ]       | |
| |  [ Read directions & play (<k> left) ] | | | [ Next flagged (1) ]       | |
| |                                        | | |                            | |
| | [CASE B: Media Unlocked / Standard Q]  | | | [ Next section: <Sec 2> ]  | |
| |  Media Bar (no download, blob URL):    | | |   (or [ Submit exam ])     | |
| |  [Play/Pause] [====----] 0:12 / 0:34   | | +----------------------------+ |
| |  Badge: Plays 1/2                      | |                                |
| |                                        | | Cell Visual States:            |
| |  [Optional Passage / Code / Diagram]   | |  * Answered: solid tint        |
| |  Scrollable stimulus container         | |  ! Flagged: accent border+icon |
| |                                        | |  Current: high-contrast ring   |
| |  Question stem (16px-18px, max 68ch)   | |  (Always paired with aria-lbl) |
| |                                        | |                                |
| |  Answer Choices (role="group"):        | |                                |
| |  [ (A) Option text                   ] | |                                |
| |  [ (B) Option text  (aria-pressed)   ] | |                                |
| |  [ (C) Option text                   ] | |                                |
| |  [ (D) Option text                   ] | |                                |
| +----------------------------------------+ |                                |
| | [ <- Previous ]              [ Next ->]| |                                |
| +----------------------------------------+ |                                |
+--------------------------------------------+--------------------------------+
```

### Mobile (`320px - 920px`)

```text
+-----------------------------------+
| <Section Name>   [01:42:18] [Exit]|
| Stepper: (1) -> (2) -> (3) [Saved]|
+-----------------------------------+
| Q 4/50 · #4/140          [ Flag ] |
| [Directions Gate OR Media Deck]   |
| [Optional Passage Box]            |
| Question stem...                  |
| [ (A) Option ...                ] |
| [ (B) Option ...                ] |
| [ (C) Option ...                ] |
| [ (D) Option ...                ] |
| [ <- Previous ]       [ Next -> ] |
+-----------------------------------+
| SECTION NAVIGATOR (stacked below  |
| or collapsible drawer)            |
| [1*][2*][3*][4!][5 ][6 ]...       |
| [First unanswered] [Next flagged] |
| [   Next section / Submit exam  ] |
+-----------------------------------+
```

**Critical Exam UI Invariants:**
- Never show clickable section tabs when `navigationMode === 'locked_sequential'`.
- Show `Save status` with `role="status"`: `Saving...`, `Saved`, `Not saved` (+ `Retry`), `Session changed` (+ `Reload`).
- Block accidental unload (`beforeunload`) ONLY while `status === 'saving' || status === 'error'`.
- Advance / Submit confirmation `<dialog>` displays exact unanswered and flagged counts and disables confirm until `status === 'saved'`.

---

## 5. Screen 4: Results & Answer Review

```text
+-----------------------------------------------------------------------------+
| H1: Exam Results                                       [Back to dashboard]  |
+-----------------------------------------------------------------------------+
| SCORE HERO PANEL                                                            |
|  Estimated / Final Score:  <Score>     | 1. <Sec 1>: 42/50 [=========---]   |
|  <pct>% correct (<n> of <total>)       | 2. <Sec 2>: 34/40 [========----]   |
|  <Scoring method / pass-fail note>     | 3. <Sec 3>: 40/50 [========----]   |
+-----------------------------------------------------------------------------+
| Answer Review   Filters: [All] [Incorrect / Blank] [Sec 1] [Sec 2] [Sec 3]  |
| > 1. <Sec 1>                                                    [Correct]   |
| v 2. <Sec 1>                                                  [Incorrect]   |
|     [ Load audio/media recording ]  (lazy authenticated blob fetch)         |
|     Transcript / Passage + Stem + Options                                   |
|     Your answer: B · Answer key: C                                          |
|     Clear explanation of why C is correct.                                  |
+-----------------------------------------------------------------------------+
```

---

## 6. Screen 5: Interactive Admin Console (Collapsible Sidebar + Mobile Drawer)

### Desktop (`>= 921px`)

```text
+--------------------+--------------------------------------------------------+
| [Brand]  [Collapse]| H1: <Active View Title>       [Refresh] [+ Add draft]  |
|                    | Signed in as @<admin>                                  |
+--------------------+--------------------------------------------------------+
| OPERATIONS         | ACTIVE VIEW WORKSPACE                                  |
| > Overview         |                                                        |
|   Orders      [ 3 ]|  Overview:                                             |
|   Exams       [ 2 ]|   [Pending: 3] [Active Exams: 2] [Revenue] [Users]     |
|   Users            |   Pending Orders Queue  |  Question Bank Summary       |
|                    |                                                        |
| CONTENT            |  Orders & Payments:                                    |
|   Questions        |   Status pills [Pending][Approved][Rejected][All]      |
|   Drafts      [ 1 ]|   Order cards [Approve][Reject] | Pricing config card  |
|                    |                                                        |
|                    |  Exams / Users:                                        |
|                    |   Search + Filter select + scrollable data table       |
|                    |   Users row action: [Make admin / Remove admin / Lock] |
|                    |                                                        |
|                    |  Questions / Drafts:                                   |
|                    |   Search + Section filter + Paged list -> Edit Dialog  |
|                    |   Edit Dialog includes [Load media preview] (auth blob)|
+--------------------+                                                        |
| <- Participant UI  |                                                        |
| [ Sign out ]       |                                                        |
+--------------------+--------------------------------------------------------+
```

### Mobile (`<= 920px`)

```text
+-----------------------------------+
| [Menu]      [Brand]    [Sign out] |
+-----------------------------------+
| H1: <View Title>        [Refresh] |
| [KPI Cards stack / 2-col grid]    |
| [Filters stack vertically]        |
| [Tables inside overflow-x: auto]  |
+-----------------------------------+
  (Clicking [Menu] slides in left off-canvas drawer + dimmed backdrop;
   Escape or backdrop click closes drawer and restores focus to [Menu])
```
