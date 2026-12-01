# /visualize-change — Interactive CR Prototype

This command has no corresponding Rule in `CLAUDE.md` — treat this file as the source of truth.

**Usage:** `/visualize-change [CR name, path, or "this" for the CR being drafted in this session]`

Covers both a brand-new feature CR and an incremental change to something that already exists — Step 3 below determines which case applies and adjusts accordingly.

Produces a single, self-contained, clickable HTML prototype that shows the CR **working inside the real application** — a usable slice of the product with the change built in, so a stakeholder can click through it as if it had shipped. It is not a CR document rendered as a web page, and not a generic mockup.

**Scope gate (mandatory):** this tool only ever prototypes a real CR. It is not a general "mock me up an idea" tool. If the user's request is not tied to an existing saved CR or a CR actively being drafted in this session, do not build anything — ask them to point to the CR (or draft/save one first via the normal CR flow) before invoking this command.

---

## The prototype is the app — hard rules (apply to every step)

1. **Only the application appears on screen.** Never show CR titles, CR or sub-CR numbers, issue numbers, checklist or acceptance-criteria text, "to clarify" or open-question lists, scope notes, explanatory captions about the change, or "new in this CR" tags. The CR is the input; the prototype is the product.
2. **No reviewer or control panel.** No floating "prototype controls", scenario pickers, "simulate" buttons, or dev toggles. Every state is reached the way a real user would reach it:
   - **Different data cases** → different sample records in the app's own lists (e.g. one record with complete details, one missing a required detail, one an external system will reject).
   - **Different roles** → the account switcher in the app's own user menu.
   - **External systems** (labs, billing, third-party services) → responses arrive by themselves after a short delay, or are already present on a seeded record.
   - **Settings** → the app's own settings screen.
3. **Assumptions live only in an HTML comment at the top of the file** — never on screen.
4. **The demo path never dead-ends.** The main flow a presenter will walk through must work end to end. A blocked, held, rejected, or error state appears only on a sample record set up to show it — never on the default path, and never in a way the presenter cannot get past. If the user says a state is blocking them, remove it from the default path.

---

## Step 1 — Resolve the source CR

1. If a saved CR name or path is given, read it from `artefacts/change-requests/`.
2. If the user means the CR currently being drafted in this chat session, use that draft directly.
3. If the CR is a group folder (master CR + sub-CRs, Rule 8), read the master and every sub-CR to understand the full scope before building anything.
4. **Mandatory gate:** if the source CR exists only in the chat session and has not been saved as an artefact yet, stop and prompt the user to save the CR first (per Rule 5). An unsaved CR means the prototype has no artefact to link back to and becomes orphaned. Proceed with the prototype only once the CR is saved, or the user explicitly confirms they want a standalone prototype anyway.

---

## Step 2 — Read the provided context (mandatory)

Context the user has supplied is to be used, not referenced as "to be attached".

1. Search the CR's own folder, `artefacts/change-requests/BA-backlog/` (including its topic subfolders), `context/`, and any folder or file the user names, for source material about this change: specifications, interface or message specs, spreadsheets, code lists, meeting notes, designs, screenshots.
2. Read every relevant file in full — every page of a PDF, every sheet of a spreadsheet.
3. Use real values from that material in the prototype: codes, statuses, field names, required fields, response behaviour, error wording, timing. Never substitute invented values where the material provides real ones; where it is silent, use clearly illustrative values and note them in the top comment.
4. **If the CR contradicts the source material** (e.g. a status the spec does not have, a required field the CR omits), stop before building and report each contradiction to the user. Offer to correct the CR first. Do not silently build either version.

---

## Step 3 — Ground the prototype in the real product (mandatory — not blue-sky)

**This is never a from-scratch mockup.** A CR almost always modifies or extends something that already exists and works in `coderepo/`. Prototyping in isolation — inventing a plausible-looking screen without checking what's actually there — produces something that looks like a different product and misleads the reviewer.

1. Apply the standard codebase priority rule (Rule 4): read every project directory in `coderepo/`; if more than one exists and the user has not said which to use, ask.
2. **Identify the module(s) the CR belongs to first**, against `artefacts/module-registry/modules.md` (always re-read before acting) and the matching area of `coderepo/`. This is the anchor for everything else — it determines which real screens, field names, data shapes, and personas the prototype must be faithful to. For a group folder or any CR spanning several modules, identify every module touched before building anything, so the prototype reads as one coherent flow through the real product rather than disconnected fragments.
3. Identify the existing feature, screen, or flow the CR touches, and read its real implementation — current UI structure, field names, states, wording, and data shapes. If the feature is genuinely new (no existing equivalent in `coderepo/`), say so explicitly before proceeding — this is the only case where more creative latitude is appropriate for the new screen's *content*.
4. **Even a genuinely new feature must never float free of the app.** Read the real navigation, layout shell, and the nearest existing parent screen and embed the new feature inside that real context — real header, real entry point, real surrounding chrome. A prototype that opens on a blank page unconnected to anything in `coderepo/` fails this step.
5. **Every control the user will touch must exist in the code, or be something the CR adds.** Tabs, buttons, drawers, modals, fields and their labels are copied from the real implementation — including *how* a thing is done (e.g. if details are edited through an "Edit" button that opens a drawer, the prototype does the same; it does not substitute an always-editable form). Do not invent screens, tabs, or entry points the app does not have.
6. Build the prototype as a faithful extension of that existing reality: reuse the real screen layout, terminology, and states as the baseline, then layer in only what the CR adds or changes. Do not mark new elements on screen (see hard rule 1); list what is new versus existing in the top comment instead.
7. From the CR's User Story, In Scope Checklist, and Acceptance Criteria, identify every distinct behaviour, state, rule, and edge case that needs to be shown working, then decide which sample record, role, or in-app action reaches each one (hard rule 2).
8. Cross-check field, role, and module names against `artefacts/module-registry/modules.md` and the role registry so the prototype uses real product terminology.
9. Do not invent functionality beyond what the CR describes and what the existing code already supports. Where the CR is ambiguous, make the simplest reasonable assumption and record it in the top comment.

---

## Step 4 — Build the single HTML file

- One self-contained `.html` file. All JS/CSS libraries load via CDN `<script>`/`<link>` tags inside that same file — no separate assets, no build step, no bundler. Tailwind's browser build via CDN is fine for reproducing the app's styling.
- Use **Alpine.js** (CDN) by default for interactivity. Escalate to **Vue 3** (CDN, no build step) only if the CR's state or logic genuinely needs it. Never React or another heavy framework. The technology differs from the real app; the product must not.
- **Match the real application's look.** Take the visual design from the codebase: colour tokens and theme variables, fonts, the app shell (sidebar, header, breadcrumbs, user menu), page layout, and the styles of buttons, badges, cards, tables, tabs, form fields, drawers and modals on the screens being extended. List the source files used in the top comment. Where the real icon set cannot load from a CDN, use simple inline stand-ins and note it.
- **Prototypes built together share one shell.** When several prototypes are built in the same session or for related CRs, they use the identical shell, theme block, sample staff names and component styles, so they read as the same app.
- **Waiting states must be visible.** Where an external system responds after a delay, keep the waiting state on screen long enough to notice and open (tens of seconds, not a few), and seed at least one record that stays in the waiting state.
- Demonstrate every In Scope checklist item and every Acceptance Criterion as a state the presenter can reach through the app — not just the happy path — within the hard rules above.

---

## Step 5 — Verify before handing back (mandatory)

Never tell the user to click something that has not been seen working.

1. Syntax-check the script.
2. Exercise the logic for every sample record and role: each flow reaches the state it is meant to show, and the default demo path has no dead ends.
3. Render the page in a headless browser (e.g. headless Chrome with `--screenshot`) and look at the screenshots: the opening screen, and each key screen the demo walks through (a scratch copy that opens directly on a given screen is fine for this). Confirm the app shell, styling and content render as intended. If no headless browser is available, say so plainly in the hand-back — do not imply a visual check that did not happen.
4. Fix anything that fails and re-verify before reporting.

---

## Step 6 — Save

1. Default save path: `artefacts/change-visualisations/`.
2. If the source CR is a group folder (Rule 8), or the prototype is large enough to reasonably cover several related CRs, ask the user whether to use a single subfolder — `artefacts/change-visualisations/{feature-slug}/` — for all related prototype files, instead of separate top-level files. Wait for confirmation before choosing.
3. Filename pattern: `{YYYY-MM-DD}-{feature-slug}-prototype.html`.
4. Respect `confirmBeforeSave` — confirm the filename and path before writing.
5. When a prototype is updated, update it in place, and refresh any copy or archive of it the user was given earlier in the session.

---

## Step 7 — Hand back

1. Report the saved file as a clickable markdown link.
2. Give a short **"how to demo it"** list in plain words: which record to open, what to click, and what the presenter will see at each step. Use the app's own names for screens and records — no CR numbers, no checklist language.
3. State what was verified in Step 5 and how (logic run, screenshots taken, or no browser available).
4. Do not generate a PDF or any other export — the HTML file is the only deliverable.
