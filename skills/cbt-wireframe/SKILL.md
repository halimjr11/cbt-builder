---
name: cbt-wireframe
description: >-
  Create domain-agnostic, framework-agnostic, Antislop-powered wireframes and UI/UX specifications
  for Computer-Based Test (CBT) applications across desktop and mobile viewports (Landing, Auth,
  Participant Dashboard, Pre-Exam Gate, Active Exam Desk + Navigator, Results/Review, and Interactive
  Admin Sidebar). Use whenever designing or redesigning CBT screens in any frontend framework.
---

# CBT Wireframe (Framework-Agnostic, Antislop-Powered, Serena-Ready)

Produce clean, accessible, high-clarity CBT wireframes that work in any UI stack (HTML/CSS, React, Vue, Svelte, Blade, Jinja, Templ, Flutter Web, Tailwind, or vanilla CSS).

## Step 1: Load Companion Antislop Skills (When Available)

Before designing or reviewing screens, load installed Antislop skills if present in the session:
- `antislop` + `antislop-ui` (visual hierarchy, color restraint, motion, density)
- `antislop-human` (WCAG AA `>= 4.5:1` contrast, keyboard navigation, focus rings, ARIA states)
- `antislop-layoutmobile` (responsive reflow `320px` to `1440px`, `>= 44x44px` tap targets, zero horizontal overflow)
- `antislop-copywriting` (direct, human UI copy; zero filler explanations; no em dashes `U+2014`)

If those skills are not installed in the current AI host, enforce the built-in gates in Step 3 directly.

## Step 2: Select & Adapt Wireframe Screens

Read [references/wireframes.md](./references/wireframes.md) and adapt only the screens and states needed by the user's `ExamBlueprint`:

1. **Landing & Access Entry:** Clear value statement, compact exam format card (`<N> Qs`, `<M> min`, section list), and primary CTA. No stock marketing fluff.
2. **Auth Modal / Page:** Native `<dialog>` or clean standalone route; minimal fields, real browser validation, clear inline errors.
3. **Participant Dashboard (Action-First):** Top banner adapts strictly to server state (Active Exam -> Resume; Free Quota -> Start Practice; Verified Credit -> Start Tryout; Pending Order -> Check Status; Locked -> Order/Request). Never bury the next action.
4. **Pre-Exam Rules Gate:** Explicit confirmation modal showing total time, whether the timer runs on disconnect, section lock rules, and credit consumption before starting.
5. **Active Exam Desk + Section Navigator:**
   - Single distraction-free workspace (no global marketing nav).
   - Sticky top bar: exam kind, current section title, server countdown timer (urgent visual state `<= 5 min`), live save state (`Saved` / `Saving...` / `Not saved` with Retry / `Session changed` with Reload), and `Exit` button.
   - Non-clickable progress stepper when `navigationMode === 'locked_sequential'` (remove clickable section tabs completely so UI matches server enforcement).
   - Optional **Directions / Media Gate** before options appear when `requireDirectionsBeforeChoices: true`; custom media bar displaying `Used/Max` plays, progress bar, Play/Pause, `controlsList="nodownload noplaybackrate noremoteplayback"`, right-click disabled, and ephemeral `blob:` URL revoked on end/unmount.
   - Sticky side **Section Navigator** (question grid showing answered/flagged/current states, `First unanswered`, `Next flagged`, and `Next section` / `Submit`).
6. **Results & Answer Review:** Score hero card with per-section breakdown bars, filter pills (`All`, `Incorrect / Blank`, per-section), expandable `<details>` items with on-demand authenticated media loader (`Load recording`) so review pages never flood the network.
7. **Interactive Sidebar Admin Console:**
   - Desktop (`>= 921px`): collapsible left sidebar (`~248px` <-> `~72px`) grouped into Operations (`Overview`, `Orders & Payments`, `Exams`, `Users`) and Content (`Questions`, `Drafts`), with live badge counts and direct `Sign out` + `Participant UI` links.
   - Mobile (`<= 920px`): top bar with `Menu` trigger opening a slide-over drawer with backdrop and `Escape` close; data tables inside `overflow-x: auto` wrappers.

## Step 3: Antislop Delivery Gate (Mandatory)

Verify every screen design and implemented view against all 6 checks:
- **Contrast & Typography:** Body text `>= 4.5:1`, large headings/UI controls `>= 3:1`, `16px+` readable question stems, clear visual distinction between answered, flagged, and active navigator cells (never rely on color alone; pair shape/icon/aria-label).
- **Native Semantics:** Use `<button type="button">` for actions, `<a href>` for navigation, `<dialog>` for modals, `<details>` for review accordions, `<progress>` for meters, `aria-pressed` / `aria-current` / `role="status"` / `role="alert"`.
- **Keyboard & Focus:** Every control reachable via `Tab`, visible `:focus-visible`, `Escape` closes modals and mobile drawers and restores focus to the trigger.
- **Responsive Reflow (`320px`, `375px`, `768px`, `1366px`):** Zero horizontal page overflow (`scrollWidth <= clientWidth + 1`), tap targets `>= 44x44px`.
- **Natural Copy:** Short imperative labels (`Start practice`, `Save & exit`, `Load audio recording`). Remove redundant explanatory paragraphs and em dashes (`U+2014`).
- **Serena Component Mapping:** Before implementing wireframes in code, list the component/template symbols cleanly so `cbt-code-craft` can build or refactor each screen without monolith files.
