# Planning Tool — IA & UI Decisions (Handoff)

## How to use this document

This is the consolidated set of information-architecture and UI decisions made during a
multi-session design exploration (late May – 1 June 2026). Your job is to update the app to match
them. **The most recent block of decisions (1 June 2026) is collected in §16; they also amend the
sections below, marked inline with ↩︎.**
Each decision includes a short rationale — **read the rationale before changing anything, so you
don't accidentally undo a deliberate choice.**

There is a working visual reference: **`prototype-c.html`** — a single-file, state-driven,
clickable prototype of the target layout. **It is the source of truth.** Where this document and
the prototype disagree, the prototype wins; tell the product owner so this doc can be corrected.

Where a decision is implementation-agnostic, treat the *behavior* as the requirement, not the
prototype's exact markup.

> **A note on history:** several decisions in here *reversed* an earlier choice. Reversals are
> called out inline as **↩︎ Reversal** and collected in §13. They are deliberate — don't "restore"
> the older behavior thinking it was lost.

---

## 1. The core mental model (most important)

Everything in the app sits on one of **three planes**. Most past confusion came from mixing them
in a single flat navigation. Keep them distinct.

- **Data plane** — the substance. The *dimensions*: Work (projects/tasks), Budget (pools of
  money), Resources (people + cost), Locations (where/when). More dimensions will be added later;
  **nothing should be hard-coded to exactly four.**
- **Lens plane** — how you look at the data: filters, per-panel representations, per-panel
  settings, and saved Views.
- **Work/output plane** — what you do around the data: Compose (reports/decks/docs), Risk, Inbox,
  Approvals.

### The single most important distinction: View vs Scenario

- A **View** is a *saved camera angle* on reality: a non-destructive, recallable bundle of
  {which panels, each panel's representation, each panel's settings, filters}. It never changes
  underlying data.
- A **Scenario** is a *forked parallel reality*: a sandboxed copy where edits don't touch master
  data. It is a **global context** (like a git branch / cloud environment) that the whole app
  inherits.

Do **not** put Views and Scenarios in the same list with identical treatment — users will assume
editing a "view" is sandboxed, and it isn't. *View = camera angle. Scenario = parallel universe.*

---

## 2. Canonical vocabulary (use these names in UI and code)

| Concept | Name to use | Notes |
|---|---|---|
| The place where data is visualized | **Workspace** (the live area = **Canvas**) | |
| One stacked visualization | **Panel** (shows a **Dimension**) | Don't name UI after the four current dimensions; keep open-ended |
| Scope control (what data is shown) | **Filters** | Lives in the right drawer |
| Per-lane form controls | **Panel settings** | Sort, density, grouping, color-by, element toggles |
| Which chart/table a panel uses | **Representation**, control labeled **"Show as"** | Do **not** call this "views" — that word is taken |
| The shared horizontal axis control | **Zoom / time scale** | Global, because it drives the shared timeline (§7) |
| Saved configuration bundle | **View** | See §1 |
| Forked sandbox | **Scenario** | Global context; see §1 & §8 |
| Authoring space (reports/decks/docs + agent chats) | **Compose** | ↩︎ Renamed from "Studio". See §10 |
| Risk surface | **Risk** | ↩︎ Renamed from "Insights". See §10 + the open question in §12 |
| Notifications | **Inbox** | Now its own destination |
| Approval / change-request queue | **Approvals** | ↩︎ Split out of Inbox into its own destination. See §10 |
| Personal landing zone (agent command bar) | **Home** | ↩︎ New destination, 1 Jun. See §16 |
| Collaboration / connected-org surface | **Connections** | ↩︎ New destination, 1 Jun. See §16 |

> **Naming caveat for code:** in the prototype the Compose screen kept the internal id `studio`
> (`screenStudio()`, `state.screen==='studio'`). Only the **user-facing label** changed to
> "Compose." When you rebuild, prefer renaming the identifier too — but be aware the prototype
> didn't.

---

## 3. Navigation shell (where everything lives, and the rule)

The target layout is the "contextual hybrid" shell — historically called **Shell C**. The
exploration also carried two dead alternatives (Shell A "canvas-first", Shell B "library-first");
**those were deleted. There is one shell. Do not reintroduce A/B.**

Four zones. The placement rule matters most:

- **Global context → top header.** Breadcrumb / current View name, the active **Scenario** pill,
  and the **Filters** toggle. *Nothing else.* Specifically **removed** from the header: global
  search bar, notification bell, risk/shield icon, user avatar.
  **↩︎ (1 Jun) The header now also carries an Insights toggle** sitting just left of the Filters
  funnel — the right drawer became a Filters/Insights toggle (see §6 and §16). This is the one
  thing now back in the header beyond breadcrumb + scenario pill + Filters.
  **↩︎ The header now renders on the Workspace only** — it was removed from Risk/Inbox/Approvals/
  Compose, which don't need a canvas breadcrumb. It was also made ~half as tall (≈54px → ≈30px:
  less padding, smaller fonts).
- **Destinations → slim left icon rail.** ↩︎ **(1 Jun) Reorganized into two groups split by a
  divider:** an *attention* group **Inbox · Approvals · Risk** on top, a horizontal divider, then an
  *app-locations* group **Home · Workspace · Compose · Connections**; the account avatar stays
  pinned at the bottom. (Home and Connections are new — see §16.)
  - **Counter pills** sit on Inbox (unread count), Approvals (pending incoming requests), and Risk
    (active risks) — i.e. the attention group above the divider. Each pill is colored to its
    dimension/meaning with a rail-colored border and caps at `99+`. Home, Workspace, Compose, and
    Connections are intentionally uncounted.
  - The divider replaces the older "counted items lead, in descending-count order" rule: grouping is
    now by *kind* (attention vs. location), not by count.
  - The old `i` logo mark at the top of the rail was removed.
  - **↩︎ (1 Jun) The rail is now light-mode**: a light warm-gray bar (`--rail:#e3e0d9`) with gray
    ink (`--rail-ink`) and a darker active ink; the active item gets a white `--surface` chip with a
    shadow. This brought the rail — the last dark element — into the otherwise light app (see §12).
  - **↩︎ (1 Jun) Mobile footer:** below a `max-width:720px` breakpoint the rail drops to a bottom tab
    bar (icons + always-visible labels, badges re-anchored), the desktop chrome (secondary panel +
    canvas) stands down, and each rail icon renders a lightweight demo list view of that
    destination's content. See §16.
- **Area-contextual navigation → adaptive secondary panel** (between rail and main). Its contents
  change by destination:
  - **Workspace:** the **Command launcher** (§9), a **Dimensions** group (toggles for what's on
    the canvas, each with its accent swatch + check when active), and the **Views** list.
  - **Compose:** Ask-Compose launcher + Overview/New-presentation/New-document, ↩︎ **(1 Jun) a
    dedicated "Templates" group** (all templates as nav rows; user-saved templates pinned above the
    built-ins with a star marker — see §16), then a **Library** list (All · Presentations ·
    Documents · Reports · Agent chats · Recorded calls), each with a count.
  - **Risk / Inbox / Approvals:** their own filter/segment lists (see §10).
  - **The secondary panel is resizable and collapsible.** Drag its right edge (≈176–440px; width
    persists across navigation); a chevron collapses it to a ~60px icon-only rail (just the
    Command `+`, dimension swatches, view eye-icons). Collapsed items show hover tooltips
    (rendered `position:fixed` so the panel's overflow doesn't clip them).
- **Local controls → attached to the canvas, never in global nav.** Filters drawer, per-panel
  controls, add-panel affordance, timeline/zoom controls.

**The boundary rule for "where does control X go":** *Does it touch the shared timeline/axis or
apply app-wide? → global (header/axis). Does it affect only one lane's internals? → panel-level.*
This is not arbitrary; it's why zoom/time scale is global and sort/density/color are per-panel.

The scenario pill and the fork ribbon (§8) appear **only on the Workspace**.

---

## 4. The canvas: horizontal lanes on one shared timeline

- Panels are **horizontal lanes stacked top-to-bottom**, each spanning the full canvas width.
  They are **not** side-by-side columns. One panel fills the canvas; two split the height; etc.
- **By default, panels resize to evenly fill the vertical container** (1 = 100%, 2 = 50/50,
  3 = thirds); internal data rows also flex to fill. Track heights use `min-height` (a floor),
  not fixed `height`, so they stretch.
  **↩︎ Reversal:** an interim design let panels keep their natural heights and scrolled the canvas
  vertically — that was replaced by even-fill.
- **Manual resize:** each panel has a bottom-right drag grip (revealed on hover); dragging sets an
  explicit height that is **stored in state (`panelH`) so it survives re-renders** (rep switches,
  zoom). Remaining panels keep flexing to fill leftover space. **Double-clicking the grip releases
  the panel back to even fill.**
- **All lanes share one identical time axis.** A single **time ruler** sits at the top of the
  canvas; every lane draws faint week/month gridlines at the same x-positions and a single
  **"now"** line (purple, with a `now · <date>` pill) that aligns vertically across all lanes.
  This vertical alignment is the entire point — it's how a change in one dimension is read against
  its effect in another (e.g., staffing a project and watching the budget curve cross its cap at
  the same point in time).
- **Real, data-driven calendar timeline** (not an abstract SVG axis): pixel model anchored to a
  real `PLAN_START` (Mon 5 Jan 2026); the ruler emits real date ticks ("Jan 5", "12"…) with bold
  month markers. Tables read real dates, not "w0/w1".
  - **↩︎ Reversal — chart return type:** representation renderers return a **data object**
    `{kind:'time', rows:[{label,h,content}]}` or `{kind:'table', html}` — **not SVG strings.**
    Bars are CSS-positioned spans on the shared week grid. (Switching away from SVG is what makes
    embedding the same charts inside Compose blocks possible — §10.)
- **One shared scroller, lockstep panning.** A single horizontal scroll container wraps the ruler
  and every lane so one scrollbar pans them together. The **ruler is sticky to the top** (pinned on
  vertical scroll) and the **label column is sticky to the left** (frozen while the timeline pans).
- **Critical technical constraint — pin the horizontal scale.** All lanes derive geometry from
  shared CSS vars (px-per-week, month step, now-x, label-gutter width) so they paint identical
  gridlines from the same origin **regardless of each lane's height.** If you let each chart scale
  independently (aspect-fit per lane), the gridlines stop aligning and the shared-timeline value is
  lost.
  - **↩︎ Reversal — alignment fix:** panel cards originally used a left **border**, which shifted
    content 1px off the borderless ruler. The border was replaced with a **box-shadow ring**
    (no layout offset) to get measured 0px ruler↔panel and panel↔panel deltas. Frame cards with
    shadow rings, not borders.
- Time-based dimensions render against this axis. (Locations is a **site-occupancy timeline**, not
  a month calendar — a calendar can't share the axis.)
- **Add a panel:** a horizontal "Add panel" strip at the bottom of the canvas, *and* the Dimensions
  toggles in the secondary panel. **Remove a panel:** a hover-revealed × in the lane header. Handle
  the empty-canvas state ("No dimensions on the canvas" + add affordance).

---

## 5. Panels: representations and settings

### "Show as" (representation) — per panel, not global

- Each lane header has its **own** representation switcher, right-justified, labeled **"Show as."**
- Each dimension exposes **only its valid representations.** A single top-level selector was
  explicitly rejected because the valid set differs per dimension. Current sets:
  - Work → Gantt (HTML phase-segment bars + dependency connectors + risk markers; rows clickable
    → detail drawer), Table
  - Budget → Area (cumulative columns), Line (stems + dots, dashed cap line + "now" dot), Table
  - Resources → (stacked) Bars (gapped weekly columns), (stacked) Area (flush), Table
  - Locations → Timeline (per-site occupancy bars), Table
- Representations include **tables** (and calendars where they'd apply), not just charts.
- When a dimension grows past ~4 representations, collapse the segmented control into a compact
  "Show as ▾" dropdown rather than spilling the header.

### Per-panel settings

- Each lane header has a settings control (sliders icon) opening a popover whose controls are
  **specific to that dimension.** Examples implemented:
  - Work: Sort by (Start date / Risk / Name), Color by (Dimension / Risk / Team), Dependencies
    toggle, Risk-markers toggle
  - Resources: Density, Group by
  - Budget: Cap-line toggle, Forecast-band toggle, Stack by
  - Locations: Group by, Show-remote toggle
- Drive these from a per-dimension schema so adding a dimension = declaring its control set, with
  no central changes.

---

## 6. Filters drawer (the right drawer)

- ↩︎ **(1 Jun) The right drawer now has two modes — Filters and Insights — chosen by a segmented
  toggle at the top of the drawer.** It was previously Filters-only. (Note the history: a combined
  "View settings" panel was rejected in favor of Filters-only in §7; Insights is *not* a return to
  that — it's a distinct read-only analytics surface, not panel/view settings. Keep view/panel
  settings out of this drawer.) **Insights** mirrors the old Analytics panel in native drawer
  styling — a burndown chart, stat tiles, and a recent-items list. See §16.
- Toggled by a **funnel icon (Filters) and an adjacent insights icon, both at the top-right of the
  Workspace header**; the drawer is closeable to reclaim full canvas width. Opening either button
  opens the drawer in that mode; the in-drawer toggle switches between them.
  - **↩︎ The filter drawer is hidden by default** (`inspectorOnLoad: false`); it renders only when
    toggled or when an object is opened. The stale-selection guard also resets it to closed.
- **One right drawer, content swaps.** Clicking a data element (e.g., a project bar) opens that
  element's **detail** in the *same* drawer. Do **not** open a second drawer to the right of the
  filter drawer — two stacked right drawers collide in scope (canvas-wide vs one element) and crush
  the canvas. If selection detail ever needs to coexist with filters, make the transient detail an
  **overlay**, never a second pushing panel.
  - **↩︎ The "‹ Filters" back breadcrumb on object-detail cards was removed.** The detail card now
    has only a close (×) button, which closes the panel entirely.
- Filter contents (mirroring the team's existing filter menu):
  - A **Match: All / Any** toggle.
  - An **Active** section: applied filters as removable rows.
  - **Add filter:** core attributes (Assignee, Collaborator, Colors, Dates, Driver, Owner, Item,
    Permission, Priority, Status, Tags, Type).
  - A **search attributes** field.
  - **Custom attributes** with a type badge (`A` text / `#` numeric) and a source subtitle
    (e.g., Mission, Spacecraft, Launch Vehicles).
- **Open item:** the custom-attribute list will get long — plan to group/collapse it by source
  rather than one flat alphabetical list.

---

## 7. Zoom / time scale (the deconstructed Display menu)

There is no standalone global "Display" menu. Its former contents were split by the scope rule
(§3): **color-by and form controls → per-panel settings (§5); time scale → the timeline itself.**

The time scale is a **continuous zoom control living in the frozen ruler corner**, global because
it drives the shared axis (a per-panel time scale would break alignment):

- **↩︎ Replaced the discrete Days/Weeks/Months segmented buttons with a `−` / slider / `+` zoom
  control.** It scales the UI continuously. Preset notches sit on the track, and a **`Weeks ⌄`**
  button opens a snap-to-preset dropdown (Months / Weeks / Days). The label live-updates to the
  active preset, or shows **"Custom"** at in-between zooms.
- **Smooth scaling without DOM rebuilds:** all horizontal geometry is driven off a single CSS var
  `--pw` (pixels-per-week, default 92), animated via a registered `@property --pw`; state holds a
  numeric `pxWeek`, not a discrete scale enum.
- **Compact ruler when zoomed far out:** below ~64px/week the ruler drops per-week day numbers and
  keeps only month labels to avoid crowding.
- **Scope deliberately kept narrow:** keyboard `+`/`−` and scroll-to-zoom were offered and
  **declined** ("slider is enough"). Don't add them without asking.
- A **"Today"** button belongs alongside the zoom control (see open item §12).

---

## 8. Scenarios

- A Scenario is a **global, forked context.** The data is modeled as a master plan plus named forks
  (e.g. "Master plan", "Q3 crunch (fork)", "Lean budget (fork)").
- Entering a fork shows a striped **fork ribbon** above the canvas:
  *"You're editing the fork **<name>** — changes here won't touch the master plan,"* with an
  **"Exit to master"** affordance. Ribbon + scenario pill appear on the **Workspace only.**
- Edits inside a scenario must not touch master data.

---

## 9. Command launcher (⌘K)

- The top of the Workspace secondary panel is a command launcher: a **`+` icon + "Command…"**
  label with a visible **⌘K** hint. On Compose it reads **"Ask Compose…"** with the same hint.
- **↩︎ It opens a centered pop-over command palette, NOT an anchored dropdown.** Dimmed/blurred
  backdrop; a large "Search, ask, or run a command…" input with a purple focus underline; uppercase
  purple section labels; a light-plum active row; right-aligned `Command` / `Coming soon` tags; and
  a footer bar (gear · Close ESC · Run ↵).
- Context-aware sections:
  - **Ask <Compose>** — natural-language ask (e.g. "What's changed?"), plus muted "Coming soon"
    rows.
  - **Commands** — context items: Workspace → New view / New scenario / Add dimension;
    Compose → New report / New agent chat / From template.
  - **Recent** — e.g. Export current view.
- Keyboard: **⌘K / Ctrl-K** opens it; ↑/↓ navigate (skipping muted rows), Enter runs, Esc closes;
  backdrop click closes.
- **Open item:** the palette search is not yet backed by a real index. Intended end state: ⌘K
  searches Views, Scenarios, Reports, and commands — the single jump-to-anything entry point.

---

## 10. Destinations: Risk, Inbox, Approvals, Compose

### Risk  ↩︎ (was "Insights")

The destination is named **Risk** and is fully designed. **Read the open question in §12 first** —
an earlier decision argued for keeping this surface broad ("Insights", with risk as merely the
first type); the latest sessions renamed it to "Risk." The prototype is the source of truth (Risk),
but confirm the long-term name with the product owner before hard-coding it everywhere.

Layout = **posture strip + project-grouped cards** (reusing existing cards / swatches / severity
tags / status dots — introduce no new visual primitives):

1. **Posture strip:** KPI tiles (projects at risk, high-severity count, budget exposure, driving-
   task count) + a **proportional distribution bar** showing the risk mix by type.
2. **One card per at-risk project** (severity tag, dimension chips, exposure count). Each risk
   inside shows a **plain-language summary**, a **worsening/stable trend**, and a **"Tasks driving
   this risk" drill-down** listing the constituent tasks with status dot, owner, and a
   **Key-driver vs Contributing** impact tag. (Exposing the tasks that *create* the risk was an
   explicit requirement.)
3. **Card actions:** *Open in canvas* (→ Workspace), *Draft risk memo* (→ Compose, pre-seeded per
   project), *Plan mitigation* (toast).
- **Left nav = live filters with counts:** All risks; By type — **Budget / Schedule / Dependency /
  Location**, each colored to the planning dimension that produced the signal; By severity —
  **High / Watch.** Selecting a filter re-renders the list.
- **Two synced entry points to the same filters:** the left-nav items and the posture-strip legend
  chips stay in sync (active highlight mirrors between them).
- *Color rationale:* each risk type is tinted to its planning dimension, deliberately reinforcing
  the dimension mental model. Note the **risk taxonomy ≠ dimension taxonomy** (Schedule/Dependency
  vs Work/Resources) — see §12.

### Inbox (notifications)  ↩︎ split from the old combined Inbox

- **Sidebar = a boxed status group (Unread / Read / All, with counts) on top, then a "By type"
  category list** (Details & Attributes, Comments, Dependencies, File Uploads, Nesting,
  Collaboration, New Team Members); category counts update live to reflect the active status filter.
- **AI notification summaries have a real home: a collapsible "Notification Summary" digest pinned
  at the top of the Inbox.** (This was an open question — "no good place for AI summaries yet" —
  resolved here.) Spark-branded header, "Last 3 hours" + refresh, three category cards (Needs
  Decision / Awaiting Review / In Progress), an AI-mistakes disclaimer; each card's "View N
  notifications" footer filters the feed and drops a clearable chip. *(Naming drifted "Catch me
  up" → final "Notification Summary" — confirm the label.)*
- **Feed rows:** unread dot, select checkbox, avatar, target/date, hover mark-read & delete, plus a
  bulk bar (selected count + clear · Mark all as read · Delete all).

### Approvals  ↩︎ split into its own destination

- Was folded into Inbox; now its own rail page (shield-check icon) using the established
  **sidebar-left / content-right** shell.
- **Field-level change requests** with real per-item diffs (`old → new` for dates/parent, `+ tag`
  pill) and per-item decline/approve (✕ / ✓).
- Grouped multi-project requests show "N projects affected" + "x of N approved" + an **Approve
  all** button.
- A **New / History** (a.k.a. Incoming / Outgoing) segmented toggle at the top of the content area;
  the sidebar boxes Incoming / Outgoing with counts.
- **Amber** (`--loc`) is the accent for proposed-change styling (arrows, new-value pills).

### Compose  ↩︎ (was "Studio")

The output space — *"you compose reports, decks, and docs, and your composing sessions live
alongside them as raw material."* Spans report generation, presentation/document building, agent
chats, and **recorded calls**. Three modes: **home → library → editor.**

- **Home:** a natural-language hero ask bar ("Ask for a report, deck, or doc…") with suggestion
  chips; keyword routing (deck/board/slide → presentation, else document); "Start from scratch"
  (blank Presentation / blank Document / Ask Compose); a 6-template gallery (Board deck, Risk memo,
  Capacity forecast, Weekly status, Program pitch, QBR one-pager) with module-colored thumbnails.
  The bottom shows a "Recent activity" preview with an "Open library" link.
- **Library (dedicated full-height view):** added to fix a bug where library nav items only
  re-rendered home below the fold and felt like no-ops. Activity feed grouped Today / This week /
  Earlier; six sections (All · Presentations · Documents · Reports · Agent chats · Recorded calls)
  in both the secondary nav (with counts) and a header tab row; cross-section search; List ⇄ Cards
  toggle; per-type hover actions (Open / Duplicate; Open-chat / Make-doc; Transcript / Make-report).
- **Recorded calls are first-class artifacts:** dark mic tile, red "Recorded" indicator, duration,
  participants, Transcript button, one-click **Make report.**
- **Editor (presentations *and* documents):** a categorized, plug-and-play **data-module palette**
  on the left; presentations get a slide-thumbnail strip with color chips, documents get a single
  page surface (no strip); a slide-/document-scoped prompt bar; and a **per-block inline prompt**
  (dark bar) with per-block controls. KPI tiles and generated text reference live plan data. Every
  artifact is tagged "built on {scenario}."

#### Compose data modules (embed live charts in documents/decks)

- Reusable viz modules embed in Compose blocks, reusing the **workspace chart functions**: Mini
  Gantt, Budget curve, Resource load, Locations, and **Milestones** (newest — see below).
- Because charts now return data objects (§4), a **`cmodViz()` helper** renders the
  `{kind, rows/html}` shape into a self-contained, width-filling block. (Skipping this is what
  caused the earlier `[object Object]` bug.)
- **Responsive width via container-query units, not percentages.** `--pw` is a registered
  `@property` of `syntax:'<length>'`, so a `%` value is invalid and silently falls back to the
  92px initial (the wrong-width bug). Final form: `--pw: calc((100cqi − labelGutter)/12)` with the
  module body set to `container-type: inline-size`.
- **Milestones module (newest):** mirrors Mini Gantt's lane layout but plots **diamonds at fixed
  dates** instead of duration bars — filled for past/now, hollow/outlined for upcoming. Registered
  in `MODS` (Timeline category, `flag` icon), placed right after `gantt` in `PALETTE_ORDER`; backed
  by a `MILESTONES` dataset and `milestonesChart()` returning the same `{kind:'time', rows}` shape.
  Its **left column differs from the gantt** — a status dot, the program name, and the *next
  milestone* (e.g. "Go-live"), not the gantt's High/Watch risk tag. Available in both documents and
  presentations. *(Reversal within its build: the left-column meta was first a pill that clipped
  program names in the ~116px gutter; reverted to plain lightweight text.)*

---

## 11. Views & the "Everything" home view

- **Views** are saved canvas configurations (e.g. Exec overview, Staffing load), listed in the
  Workspace secondary panel.
- **↩︎ The default/home view was renamed "Full Picture" → "Everything"** and moved to the **top** of
  the Views list. It carries a **home icon** at the right of its row, marking it the permanent reset
  view that always shows all dimensions (tints brand-plum when active; tooltip "Permanent reset
  view — shows everything").
- **"Save view" is contextual:** the save CTA surfaces only when the canvas has changed
  ("The canvas has changed — save it as a new view" / "Unsaved canvas changes"). Views are explicit
  snapshots.

---

## 12. Visual system (light guidance)

- **Dimension accent colors** (each dimension's identity, used consistently): Work = plum,
  Budget = green, Resources = blue, Locations = amber. Reuse the existing tokens (`--work`,
  `--budget`, `--res`, `--loc`, `--line`, shadows, etc.) — don't invent new primitives for new
  screens.
- **Brand plum is the primary/active accent** — the "Command…" primary button, the active
  home-view tint, the timeline "now" line/pill, command-palette focus/active states.
- **Amber (`--loc`) = "proposed change"** styling (Approvals arrows and new-value pills).
- **Frame cards with box-shadow rings, not borders** (avoids 1px layout shifts; see §4).
- Iconography: settings/adjust controls share a common sliders glyph family so per-panel and other
  adjustment controls read as one system. Collapsed-secondary-panel items get hover tooltips styled
  like the rail's label tooltips.
- The "Command…" launcher must read as an obvious clickable **button** (filled plum, white text,
  `+` tile, shadow/hover-lift/press), visually distinct from the list items below it.
- **↩︎ (1 Jun) Light theme throughout.** Warm-paper background (`--bg:#f4f3f0`), white surfaces,
  dark ink. The nav rail was the last dark element and was brought into light mode on 1 Jun — it is
  now a light warm-gray bar (`--rail:#e3e0d9`) with gray ink and a white active chip. (Earlier notes
  describing a "deep plum-black rail" / dark theme are superseded.)
- **Severity vocabulary: High / Watch.**
- **Open item — AI-summary body font:** the Notification Summary body was rendered in **sans**
  (the serif "editorial" look wrapped too tall in the narrow grid). Not confirmed; flag if you
  revisit.

---

## 13. Reversals — do NOT "restore" these

Each of these walked back an earlier choice on purpose. Listed so you don't reintroduce the old
behavior:

1. **Three shells (A/B/C) → one shell.** Dead Shell A/B code removed; only the contextual hybrid
   remains. (Some shell-only dead CSS — `.sidebar`, `.toolbar`/`.chip`, `.hdr.slim`, `.hdr-time`,
   `sec-sub` — may still linger as harmless unused rules; a cleanup pass was offered but not
   confirmed.)
2. **"Insights" → "Risk"** as the destination name (see §10 + open question §12).
3. **"Studio" → "Compose"** rename + full rebuild (label only; internal id stayed `studio`).
4. **Combined Inbox → separate Inbox + Approvals** destinations.
5. **Charts: SVG strings → data objects** (`{kind,rows/html}`), enabling `cmodViz()` reuse in
   Compose.
6. **Panels: natural-height + vertical scroll → even-fill** (with manual drag-resize + dbl-click
   release).
7. **Zoom: discrete Days/Weeks/Months buttons → continuous slider** (with snap-preset dropdown).
8. **Command launcher: anchored dropdown → centered popover palette.**
9. **Header: on every page → Workspace-only**, and ~half as tall; search bar removed.
10. **Filter drawer: open by default → hidden by default**; object-detail "‹ Filters" breadcrumb
    removed.
11. **Card framing: left border → box-shadow ring** (1px alignment fix).
12. **"Full Picture" → "Everything"** home/reset view, moved to top with a home icon.
13. **(1 Jun) Rail: flat count-ordered list → two groups split by a divider** (attention:
    Inbox/Approvals/Risk · locations: Home/Workspace/Compose/Connections).
14. **(1 Jun) Right drawer: Filters-only → Filters/Insights toggle** (and the header regained an
    Insights button alongside Filters). Insights is a read-only analytics surface, *not* the
    rejected "View settings" panel.
15. **(1 Jun) Rail: dark plum-black → light-mode warm gray.** The app is now light theme throughout.

---

## 14. Open decisions — do NOT invent answers to these

Flag these to the product owner rather than guessing:

1. **Risk vs Insights — the name conflict.** An earlier, deliberate decision argued the surface
   should stay broad ("Insights": risk is the *first* type, with anomalies/opportunities/
   optimizations to follow — *"don't hard-code it as a Risk page"*). The latest prototype renamed it
   to "Risk." Confirm which is the intended long-term direction before hard-coding. (Risk should
   also still surface **inline on the canvas** — e.g. risk markers on the Gantt — not only as a
   destination.)
2. **Risk taxonomy vs dimension taxonomy.** Risk filter types are Budget / Schedule / Dependency /
   Location, while dimensions are Work / Budget / Resources / Locations. Intentional (risk types ≠
   dimensions) or should they reconcile?
3. **View save/recall is not yet wired.** A View must save and restore composition (which panels) +
   each panel's representation + each panel's settings + filters. Decide and implement persistence.
4. **Scope of panel settings:** travel **with the dimension** (Work always sorts by risk
   everywhere) or **with the View** (each saved View remembers its own panel settings)? The leaning
   is *with the View*, because that's what makes a View reproduce exactly — confirm before building.
5. **"Today" button** is currently decorative; it needs a real horizontal scroll/zoom target model
   on the timeline to do anything.
6. **Command-palette search index** (see §9).
7. **Custom-filter grouping** (see §6).
8. **AI-summary card font** (sans vs serif) and final **"Notification Summary"** label (see §10/§12).
9. **Recorded calls** are modeled as artifacts, but live call *recording/surfacing* isn't built —
   confirm scope.
10. **Dead-CSS cleanup** from the shell consolidation (§13.1) — offered, not confirmed.

---

## 15. Implementation checklist

- [ ] Adopt the vocabulary in §2 across UI strings and code identifiers (incl. Compose, Risk,
      Inbox, Approvals; consider renaming the `studio` id).
- [ ] One shell only (contextual hybrid). Do not reintroduce Shell A/B.
- [ ] Navigation: slim rail **Inbox · Approvals · Risk · Workspace · Compose** with live counter
      pills on Inbox/Approvals/Risk; account avatar at the bottom; no logo mark.
- [ ] Header = context only (breadcrumb + scenario pill + Filters toggle), **Workspace-only**, ~30px
      tall, no search/bell/shield/avatar.
- [ ] Secondary panel: adaptive per destination; resizable (≈176–440px, width persists) and
      collapsible (~60px icon rail) with hover tooltips.
- [ ] Canvas: horizontal lanes on one shared time axis; **even-fill by default** + drag-resize grip
      (persisted height, dbl-click to release); single purple "now" line; sticky ruler + frozen
      label column; one lockstep horizontal scroller; **pin horizontal scale across lanes + ruler.**
- [ ] Charts return **data objects** (`{kind,rows/html}`), not SVG; frame cards with box-shadow
      rings.
- [ ] Per-panel "Show as" switcher with dimension-specific valid sets; per-panel settings popover
      from a per-dimension schema.
- [ ] Filters-only right drawer, **hidden by default**, with Match/Active/Add/search/custom
      structure; element detail swaps into the *same* drawer (no second right drawer, no back
      breadcrumb).
- [ ] **Continuous zoom slider** in the ruler corner (CSS `--pw` / `@property`) with snap-preset
      dropdown + "Custom" label + compact-ruler-when-far-out; no standalone Display menu; color-by
      and form controls live in panel settings.
- [ ] Scenario as a global forked context with the fork ribbon + "Exit to master" (Workspace only);
      scenario pill on Workspace only.
- [ ] Command launcher ("+ Command…" / "Ask Compose…", ⌘K) as a **centered popover palette** with
      context-aware sections (Ask / Commands / Recent).
- [ ] Risk destination (posture strip + project cards + driving-task drilldown + synced left-nav/
      legend filters), **plus inline risk markers on the canvas**; honor the §14.1 name question.
- [ ] Inbox (status-box + by-type filters + pinned AI "Notification Summary" + bulk actions).
- [ ] Approvals (field-level diffs, group approve-all, New/History toggle, amber proposed-change
      accent).
- [ ] Compose (home → library → editor; template gallery; recorded calls as artifacts; plug-and-play
      data modules incl. **Milestones**; `cmodViz()` + container-query sizing; per-block prompting).
- [ ] Views list with the **"Everything"** home/reset view at top (home icon); contextual "save
      view" CTA on canvas change.
- [ ] Dimension accent colors applied consistently; reuse existing tokens.
- [ ] Surface the §14 open decisions to the product owner before implementing them.
- [ ] **(1 Jun) Light theme throughout, incl. the light-mode rail; rail grouped into attention
      (Inbox/Approvals/Risk) + locations (Home/Workspace/Compose/Connections) split by a divider.**
- [ ] **(1 Jun) Home and Connections destinations** (placeholder surfaces — §16.1, §16.2).
- [ ] **(1 Jun) Filters/Insights drawer toggle** (+ header Insights button); Insights = read-only
      analytics (burndown + stat tiles + recent list).
- [ ] **(1 Jun) Compose Templates group** in the secondary nav (user templates pinned + starred).
- [ ] **(1 Jun) Mobile footer nav** below 720px with per-destination lightweight list views.

---

## 16. Decisions from 1 June 2026 (latest session block)

Six short sessions on 1 June. All are reflected in `prototype-c.html` (the source of truth) and
amend the sections above (see the ↩︎ markers). Listed newest-relevant-first by topic.

### 16.1 New destination: **Home**

- A new **Home** destination on the rail, placed at the **start of the app-locations group** (above
  Workspace, below the attention divider). New screen `screenHome()`; id `home`; registered in
  `SCREENS` and the `places` array of `railEl()`.
- **It is an explicit placeholder**, labeled as such in-surface ("nothing here is wired up yet").
  The centerpiece is an **agent command bar** — a single input ("Ask the agent to do something…")
  plus suggestion chips ("Summarize where Atlas stands", "What needs my attention today?", …) — to
  sketch *directing an agent from a personal landing zone*. Below it are demo-only "Your projects"
  and "Recent activity" tables so the surface reads as a real home-in-waiting.
- **Intent:** a customizable, per-person landing zone. Don't over-build it — the agent command bar
  is the idea being tested, not the tables.

### 16.2 New destination: **Connections**

- A new **Connections** destination on the rail, placed **last in the app-locations group** (below
  Compose). New screen `screenConnections()`; id `connections`; new `connections` icon (linked
  nodes); registered alongside Home.
- **Also an explicit placeholder.** It sketches the **collaboration / connected-org layer**:
  "Connected organizations" (recommendations to connect — partners/suppliers/funders that overlap
  your programs, with Connect CTAs), "People you're collaborating with" (teammates + partners with
  **live presence** — online/away/offline dots), and a "Coming to this surface" grid (shared
  workspaces, conversations, shared scenarios, access & trust).
- Reuses existing card/avatar/dimension-color primitives — no new visual language.

### 16.3 Light-mode rail (app is now fully light theme)

- The nav rail was **the last dark element**; it was redesigned to fit the light theme: light
  warm-gray bar (`--rail:#e3e0d9`, intentionally a touch darker than the inner sidebar), gray ink
  (`--rail-ink`), darker active ink (`--rail-ink-active`), and a **white `--surface` chip with a
  shadow** for the active item. Icons were "flipped" to read on light.
- Net effect: the whole app is now **light theme** (warm-paper `--bg`, white surfaces). Supersedes
  the old "dark theme / deep plum-black rail" note in §12.

### 16.4 Compose **Templates** group in the secondary nav

- The Compose secondary nav gained a dedicated **"Templates"** section between the
  New-presentation/document actions and the Library list. Each template is a nav row
  (`tplNavItem()`, deck vs. doc icon + accent).
- **User-saved templates (`USER_TEMPLATES`) are pinned above the built-ins** (`allTemplates()` =
  user-first) and carry a **star marker** ("Your template"). This is in addition to — not a
  replacement for — the template *gallery* on the Compose home (§10).

### 16.5 Filters/**Insights** drawer toggle

- The right drawer became a two-mode drawer: a **Filters / Insights segmented toggle** at its top.
  The Workspace header gained an **Insights icon button** next to the Filters funnel; either opens
  the drawer in its mode.
- **Insights** re-homes the old Analytics panel into the drawer in native styling: a **burndown
  chart** (ideal vs. done over a multi-year axis), **stat tiles**, and a **recent-items list**.
  It is **read-only analytics** — deliberately *not* the rejected "View settings" panel (§7) and
  *not* panel/view settings. Keep those out of this drawer.
- Caveat to §3/§6: this is the one thing added back to the header beyond breadcrumb + scenario pill
  + Filters. The "right drawer is Filters only" rule (§6) and "header has only the Filters toggle"
  (§3) are updated accordingly.

### 16.6 Mobile footer navigation

- Below a **`max-width:720px`** breakpoint the shell goes single-column and **the icon rail drops to
  a bottom tab bar** (`order:5`, horizontal, icons + always-visible labels, badges re-anchored
  under the icon; logo and spacer hidden; safe-area padding for the home indicator).
- The **desktop chrome stands down** on mobile (`.secondary`, `.sec-resize`, `.main` hidden) and is
  replaced by a **lightweight, demo-only list view per destination** (`mobileListEl()` /
  `mlRow()`): Workspace → projects (with dimension chips), Risk → risks, Inbox → notifications,
  Approvals → incoming requests, Compose → library items. The footer's existing `data-go` handler
  drives it — tapping an icon re-renders and swaps the list.
- **Scope:** this is a *demonstration* of the responsive pattern, not a full mobile build — the list
  views are intentionally lightweight. Treat the breakpoint behavior (rail→footer, chrome→list) as
  the requirement; the list contents are illustrative.
