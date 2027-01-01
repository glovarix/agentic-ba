# /generate-product-documentation — Product Documentation for Named Modules

Generate a PD — Product Documentation artefact for one module, several named modules, or every
module in the registry, using `templates/PD-Product-Documentation.md`. Each PD describes a module
strictly as it is implemented in `coderepo/` today. Rule 27 governs every PD this command produces.

**Two ways in, one process.** A PD can still be requested in plain words as usual ("document the
Orders module", "PD for all modules") and classified under Rule 1, or started directly with this
command. Either way, follow the steps below. The command only skips the classification step — the
module confirmation, rules, save paths, and sanity check are identical.

## Usage

```text
/generate-product-documentation {module name}[, {module name}...]
/generate-product-documentation all
```

- Module names are matched against `artefacts/module-registry/modules.md` — by name or slug, case-insensitive.
- `all` means every module in the registry.
- With no argument, list the registry's modules and ask which to document.

## Step 1 — Read the inputs (every run, never from memory)

1. `preferences.json` if it exists, otherwise the defaults in CLAUDE.md.
2. `templates/PD-Product-Documentation.md` — use the template exactly as it is on disk.
3. `artefacts/module-registry/modules.md` (fall back to `context/modules.md`).
4. `artefacts/role-registry/roles.md` (fall back to `context/roles.md`).

**Gates:**

- **No codebase** — stop. A PD documents what was built; with nothing in `coderepo/` there is nothing to document. Say so plainly.
- **No role registry** — run `/generate-role-registry` first, as Rule 27 requires, then continue. Do not accept typed-in roles instead.
- **No module registry** — offer `/generate-module-registry` or let the user type the module name(s); if typed, note in the sanity check that the names could not be verified.
- **More than one project in `coderepo/`** — ask which to use.

## Step 2 — Resolve and confirm the module list

- Match each requested name to a registry row. Correct obvious misspellings to the registry name and say so.
- A name with no registry match is not drafted — report it and ask whether it is a different module or genuinely missing from the registry.
- A registry module with no implementation in code gets no PD (Rule 27). Report it and suggest a registry correction or a CR instead.
- Respect `confirmBeforeGenerate`: list the resolved modules, the output path(s), and the role columns, then wait for confirmation. One confirmation covers every file in the run — do not ask again per file.

## Step 3 — Draft each PD from the code

For each module:

1. Work out where the module lives in this codebase by reading it. Never assume a folder layout.
2. Establish each default role's access from what the code actually enforces — default permission sets, server-side checks, and on-screen gating. Where screen and server disagree, document what a user actually experiences and record the disagreement in the sanity check.
3. Collect the facts before writing. Build a working list from the code, noting where each one was found:
   - what the user sees: screens, tabs, buttons, field names, statuses, and the options in each list
   - the rules: required fields, limits, timings, default values, and what is blocked and when
   - what the system does by itself: warnings, alerts, who receives them and how often, and records it creates in other modules

   Take each label and value from the code that shows or enforces it, not from a comment, a similar
   name, or an older PD. An older PD is never a source: it may be out of date. Keep the list out of
   the PD. It is for checking, not for publishing.
4. Fill every template section from that list: header, Overview (with `**Default roles:**` and `**Related modules:**`), App Flow, Features by Role, Module Connections, Notifications & Triggers, Known Limitations. No other sections. No extra tables either: put limits, accepted values, and status rules in the Notes column of the feature they belong to, or in Known Limitations.

**Role rules (Rule 27):**

- One Features by Role column per registry role, in registry order, each header written Display Name (`code_identifier`). Never pad, drop, or invent a column.
- Every cell is evidenced: View, Create, Edit, Delete combinations, `—` for no access, or `(placeholder — Dev to confirm)` where the code does not settle it.
- `**Default roles:**` lists only the registry roles that actually have access to this module.

**Writing rules (Rule 3):** the people who read a PD are not developers. Write so that someone who
has never seen the code can follow it on the first read. Use the configured language, present tense,
active voice, and no emojis.

- **Clear** — use the button, tab, field, and status names exactly as they appear on screen. Explain an abbreviation or specialist term the first time it appears. Give real values ("up to 500 characters", "15 minutes before the due time"), never "a limit" or "a set time".
- **Accurate** — find each fact in the code before writing it. Never invent behaviour. Use the same name for the same thing throughout, and make sure no section contradicts another.
- **Natural** — write the way you would explain it to a colleague. One idea per sentence, about 20 words at most. Say who does what and what happens next.
- **Nothing only a developer would understand** — no file paths, table or field names, permission strings, background jobs, feature flags, or similar. Say what the user sees instead. The only code-level string allowed is a role's code identifier, where the template asks for it.
- **Unclear or broken behaviour** — keep defects, security gaps, and open questions out of the PD and report them in the sanity check. Known Limitations lists only limits a user would run into. The one exception is a Features by Role cell the code does not settle, which keeps its placeholder.

| Instead of | Write |
| --- | --- |
| Reviews a subscription whose end date has passed; confirms removal or extends the end date | When a subscription passes its end date, staff review it and either cancel it or set a new end date. |
| Triggered by a background job when an order passes the configured threshold | Managers get an alert when an order is overdue. |
| Creation is blocked where mandatory field validation fails | The form cannot be saved until every required field is filled in. |

**Before saving, check the draft in three passes:**

1. **Nothing wrong** — match every name, option, status, number, role, and alert in the PD to the fact list. Verify anything that is not on the list in the code, or remove it.
2. **Nothing missing** — go through the fact list for anything the PD leaves out. Add it if a user would notice it, such as a warning, an alert, a limit, or something the system does by itself. Leave out minor detail; the PD stays short.
3. **Easy to read** — reread the whole PD as a first-time user. Rewrite any sentence that needs a second read.

**Never in the PD:** a Sanity Check section or any sanity-check content (Rule 4). Do not read the module's PRD (Rule 21).

## Step 4 — Save

Respect `confirmBeforeSave` (the Step 2 confirmation counts for the whole run).

| Run | Save to |
| --- | --- |
| One module | `artefacts/product-documentation/{YYYY-MM-DD}-{module-slug}-PD.md` |
| Two or more modules | `artefacts/product-documentation/{YYYY-MM-DD}-modules/{YYYY-MM-DD}-{module-slug}-PD.md` |

Slugs come from the registry's Slug column. If a file already exists, ask whether to replace it or create a new version — never overwrite silently.

## Step 5 — Sanity check

Run the full Rule 4 sanity check for every PD, plus Rule 27's PD additions: every role column checked against the registry and the code, any registry role the module does not use, and any access enforced for a role the registry does not list.

- **One module** — show the sanity check in the chat response only.
- **Two or more modules** — show a summary in chat (cross-cutting findings and every ❌ blocker), and also save one common document beside the PDs: `{YYYY-MM-DD}-modules-PD-sanity-check.md`, with the cross-cutting findings first and then one section per module. It is a review record for the BA, never part of any PD.

If any ❌ items are found, offer a CLQ — Client Clarification Request, as Rule 4 requires.

## Running many modules

For more than a few modules, split the work across parallel subagents, a handful of modules each, all
working from one shared brief that carries the rules above. To keep a large run resilient:

- Subagents do not start subagents of their own.
- Each PD is written to disk as soon as it is drafted, so an interrupted run keeps its finished work.
- On a retry, skip any module whose file already exists.
- Each subagent returns its sanity checks in its final message for the common document; it never writes them into a PD.

After the run, check every file: all template sections present, one column per registry role, no
code references or emojis in the body.

## Rule 9

If the run surfaces a module that is missing from the registry and genuinely exists in code, propose
the registry addition after saving and wait for confirmation.
