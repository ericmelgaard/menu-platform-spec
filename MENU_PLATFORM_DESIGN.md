# Menu Platform Design: Product Database, ETL and Scheduling

| | |
|---|---|
| **Status** | **Proposed — awaiting approval.** No build work starts until this is approved. |
| **Version** | 2.25 · 2026-12-26 |
| **Owner** | Eric Melgaard |
| **Scope** | Three connected systems behind Operator Hub menus: the **product database** (what an item is), the **ETL server** (every call to Webtrition and POS sources) and **scheduling + validation** (where and when an item shows on smart labels and signage menu zones). Infrastructure, SQL tables, logic, APIs, security, service levels, UI representation and requirements for all three. |
| **Source of truth** | This file: `MENU_PLATFORM_DESIGN.md` in the public repo [`ericmelgaard/menu-platform-spec`](https://github.com/ericmelgaard/menu-platform-spec). Rendered at https://ericmelgaard.github.io/menu-platform-spec/ (rebuilt on every push). Any rendered page is a copy of it. Change this file first, add a row to the change log, then rebuild. |
| **Proposed — confirm** | Items marked this way are recommendations waiting for the owner's decision; they're listed in §19. Build to them unless §19 says otherwise. |

## Using this document

This document is the single, connected reference for three systems that only work together: the
**product database**, the **ETL server** and **scheduling + validation**. They share identities
(products per MRN + portion and their station + daypart variants, POS item ids and size modifiers), events and data, so they're specified in one place: a change to
one is checked against the other two here. It covers the infrastructure, the SQL tables, the logic, the
APIs and what the UI must show, and it's written so that people and AI coding agents can answer build
questions from it directly.

| System | Specified in |
|---|---|
| **Product database** | §2, §7 (tables), §11 F3, F4, F9, F9b (flows), §12.1 (API), `R-PD-*`, `R-DB-*` |
| **ETL server** | §2, §5 (freshness and sync), §8 (tables), §11 F1–F3 (flows), §12.2 (API), `R-ETL-*`, `R-INF-*` |
| **Scheduling + validation** | §2, §4 (life of a menu item), §9 (tables), §11 F5–F15 (flows), §12.3–12.6 (APIs), `R-SCH-*`, `R-API-*` |
| **Shared by all three** | §3 infrastructure, §6 identities, §10 retention and scale, §13 security, §14 service levels, §15 UI, §17 build plan, §18 decisions |

**Where to find what**

| Question | Read |
|---|---|
| What is this platform and why is it built this way? | §1 Goals, §2 Architecture, §4 Life of a menu item |
| What's the product database spec? | §1.1, §7 tables, §12.1 service request API, F3, F4, F9, F9b, `R-PD-*` |
| What does the ETL do, and what does it store? | §1.2, §5 freshness and sync, §8 tables, F1–F3, §12.2, `R-ETL-*` |
| What does scheduling do, and what does it store? | §1.3, §4, §9 tables, F5–F15, §12.3–12.6, `R-SCH-*`, `R-API-*` |
| How do the three systems talk to each other? | §2, §3 (I1, I4, I7), §12.1–12.3, events in F9 and F12 |
| What infrastructure do we need? | §3 Infrastructure choices, §10.4 Scale, §13 Security, §14 Service levels, requirements `R-INF-*` (§16) |
| What SQL tables do we need? | §7 Product database, §8 ETL, §9 Scheduling, §10 Retention, requirements `R-DB-*` |
| How does data stay fresh? What is cached, what is computed? | §5 Freshness and sync, §5.7 Compute on change, look up on read |
| How does Webtrition data get in, and which stores are switched on? | §5.8 Webtrition workflows and the site list |
| How is an item recognized when a new menu replaces an old one? | §6.1 Matching across menus |
| Which fields does a product have, and who can change them? | §7.6 Product fields, §7.7 Allergens |
| How do brands (micro concepts) fit in, and how does a label or sign take suggestions from one? | §6.2 Brands, §4.10 Suggestions from a brand or station |
| How do source fields become WAND attributes, and what is an item template? Which source controls the price? | §7.8 Attributes, templates and mapping |
| How does an item become a WAND item: imported from a store, or made by the brand? Where do translations go? | §7.9 Two ways items are made |
| How do combos, sizes, flavors, add-ons and other modifiers work? How is their price worked out? | §7.10 Combos and options |
| How do physical places, menus, positions on a menu and meal stations relate? Where can an item's name or price differ? | §6.4 Places, menus and positions |
| What does a device or partner receive? | §12.4 Menu response, §12.5 Offline package, §12.6 Errors and limits |
| How does a specific behavior work? | §11 Logic flows (`F1`–`F15`) |
| How do people, devices and services authenticate? | §13 Security and access |
| What must the UI show? | §15 UI representation, requirements `R-UI-*` |
| What is the testable list of requirements? | §16 Requirements (every one traces to a section) |
| In what order do we build, and how do we know a phase is done? | §17 Build plan |
| Why was a choice made? | §18 Decisions (`D1`–`D158`) |
| What is still undecided? | §19 Open items and proposed decisions |

**Instructions for AI agents using this document**

- Treat this file as the source of truth. Answer from it, and cite the section, flow (`F…`), decision
  (`D…`) or requirement (`R-…`) you used.
- Use the table and column definitions in §7–9 as written. Don't invent tables, columns, states or
  endpoints. If something needed isn't here, say so and point to §19 rather than filling the gap.
- Items marked **Proposed — confirm** are the current plan; mention that they're awaiting confirmation.
- For UI work, check §15 and the `R-UI-*` requirements, and follow the repository's UI style guide
  (`CLAUDE.md` in the Operator Hub repo, `OpHub_Playground`) for components and wording.
- If code and this document disagree, this document wins until it's changed on purpose (change it first,
  then the code).

## 1. Goals and non-goals

### Guiding principle: the system adapts to what people actually do

**People create menus when they feel they should, rename stations mid-menu, and use names that aren't on any
approved list. The system works with what they did; it doesn't require them to follow the rules (D101).**
When this document doesn't cover a case, settle it this way:

- **Keep working.** An unexpected name, date or gap never blocks scheduling, showing or pricing an item.
- **Don't assume.** No fixed menu length, schedule, naming style or complete setup.
- **Keep people's work.** Schedules and local values survive changes in the source wherever a match is certain.
- **Suggest, don't guess.** When a match isn't certain, offer it to a person and carry on without it.
- **Fix it locally.** Exceptions are handled at the store or company, without loosening the shared rules.

This doesn't relax safety data: allergens and nutrition are never guessed, and never filled in (§7.7).


Shared goals:

- Support two kinds of menu with one platform:
  - **Webtrition menus**: scheduled at the site on a menu cycle (usually 4 weeks). Webtrition is the
    system of record for those items. WAND adds site and company enrichment, validates items against
    the day's menu, and places them in the right positions.
  - **Retail menus**: relatively static. The WAND product database is the system of record. Items are
    made at the concept and linked to any number of POS APIs.
- Keep every store working when a source (Webtrition, a POS) is down.
- Hold only the data that's needed, for as long as it's needed (§10).
- Nothing slow in front of the UI. Run as an enterprise service (§10.4).

### 1.1 Product database

- Every item on a menu is a **projection**: a WAND product over one or more linked sources plus
  overrides at concept, company and store (§7).
- Source data keeps flowing in for mapped attributes; links fill attributes in priority order,
  unless the item names a source for one (§7.8); a POS
  can be swapped by remapping, never by re-creating products.
- Retail projections are owned by the concept; Webtrition and custom projections by the company.
- Each store has an always-available, resolved product set (`location_products`).
- Reached by every other system only through its service request API (§12.1).

### 1.2 ETL server

- The only system that calls Webtrition or a POS.
- Seeds a store's menu cycle, detects new menu templates, validates here and now on each source's sync
  policy, answers uncached and forced requests within source limits (§5).
- Holds the short-lived validation cache and the POS staging catalogs; creates and refreshes
  projections in the product database.

### 1.3 Scheduling + validation

- Schedules what each smart label and signage menu zone shows, by daypart, day and week, from a
  Core Menu plus week overrides and recurring weeks (§4.7).
- **For Webtrition, schedules against the validation response**: what can be scheduled on a date is
  what Webtrition has on the menu for that date; the product database enriches it and keeps each
  variant's identity across dates (§4).
- Resolves menus when something changes and serves them to devices, signage and partners, online and
  offline (§5.7, §12.4, §12.5).

**Non-goals**

- How attributes display on labels or signage (out of stock, badges, colors). Out of stock is just an
  attribute here.
- Rebuilding Webtrition's recipe, menu or cycle systems.
- **Product database features menus don't need.** This document specifies the product database only as
  far as menus require (projections, links, attribute maps, overrides, store product sets, POS mapping,
  catalogs, terms, categories). Images, variations, customizations and the other product editing
  features are outside its scope and must not conflict with the tables here.
- The existing playground product tables. The product database can be built new.

## 2. Architecture

Three systems with separate responsibilities.

```mermaid
flowchart TB
  subgraph Sources
    W[Webtrition, direct<br/>+ menu templates]
    P[POS / retail APIs<br/>full catalog each pull]
  end
  E[ETL server<br/>always on]
  PD[(Product database<br/>projections, links,<br/>overrides, location products)]
  S[(Scheduling + validation<br/>targets, weeks, items,<br/>resolved menus)]
  D[Labels via AIMS<br/>signage players<br/>public API]
  W --> E
  P --> E
  E -- service request API --> PD
  S -- validate, source menu --> E
  S -- service request API --> PD
  PD -- product.changed --> S
  S -- resolved menus --> D
```

| System | Owns | Never does |
|---|---|---|
| **ETL server** | Every call to a source. Attribute maps. The Webtrition validation cache (this week and next). POS staging catalogs. Creating and refreshing projections. | Store schedules or local overrides |
| **Product database** | What an item *is*: projections, source links, harvested values, overrides at concept / company / store, and each store's always-available product set (`location_products`). Reached only through its **service request API**. | Know which day or target an item is on |
| **Scheduling + validation** | Where and when an item shows: targets, Core Menu, weeks, scheduled items (one per day), variant day links, order locks, resolved menus. For Webtrition targets it works from the **validation response first**. | Call a source directly, or store product attributes beyond a one-day override |

## 3. Infrastructure choices

| # | Choice | Why | Rejected |
|---|---|---|---|
| I1 | **Three separate systems** (ETL, product DB, scheduling) | The product database serves many APIs and locations beyond menus. Scheduling only places items. Source calls stay in one place. | One combined menu service: mixes the system of record with scheduling, and source outages leak into the UI |
| I2 | **ETL is an always-on service** answering direct calls. Background work runs on workers or a nightly job. | Rule: no slow DAGs in front of a UI. `validate` and `source-menu` are called while a person waits. | Airflow DAGs on the request path. Airflow is allowed only for the nightly batch. |
| I3 | **Day-level validation cache in the ETL** (`source_menu_days`): one day per call, for validation and for building weeks | Freshness is per day; today can be re-validated every 15 minutes without re-pulling the week. Webtrition is read direct from Compass, which has no cache (§5.8), so this *is* the cache, and it keeps a stale copy when a source is down. | Week snapshots only. Calling the source per request. Keeping dated Webtrition items long. |
| I4 | **Product database behind a service request API** | Many callers (scheduling, ETL, other apps). Lets the product DB change inside without breaking callers. | Shared tables joined directly by scheduling |
| I5 | **`location_products`: a resolved product set per store**, rebuilt on change | Enrichment for every item, the primary list for retail, and the fallback when Webtrition can't answer. A store works when sources are down. | Resolving through the source chain on every read |
| I11 | **Webtrition scheduling reads the validation response first** (§4) | Webtrition is the system of record for what is on a menu on a date; WAND schedules and validates against that | Scheduling from the product database and only checking against Webtrition afterwards |
| I12 | **Scheduled items are per day and store identity; the match to a menu item is stored once per variant and date** (`variant_day_links`) | Webtrition has one menu item per date, meal period and station, so one scheduled item per day lines up with at most one menu item. Whether a variant is on the menu on a date is the same for every target, so it's stored once, and a Core Menu item (a weekday, no date) resolves against any date. A scheduled item survives until its date's menu item exists and keeps a visible record of what it matched | A weekly row with day masks and a link per row per date (v2.6 and earlier); storing a menu item id on the scheduled item; keeping matches only inside cached menus |
| I14 | **A compact record of what was shown** (`shown_menus`) for past days | Past days never change and must be answerable ("what did the label show last Tuesday?") even after products are renamed or repriced | Rebuilding past days from today's product data |
| I15 | **Every date is readable by UI and API the same way** (§5.6) | An endpoint asking for a future date must get the same answer the UI shows | API reading only the cached window |
| I13 | **Dated rows stay slim; detail is stored once per product**; date-keyed tables are partitioned by date | Keeps the cache about 10x smaller (§10) and makes retention a partition drop | Nutrition and allergens copied onto every dated row |
| I6 | **Resolved menus cached** for this week and next, with a hash | Devices, signage, the AIMS push and the public API read only this. The hash decides whether to push. | Resolving on every device request |
| I7 | **Events, not polling**, between systems (`product.changed`) | Product and price changes reach menus right away without scans | Nightly reconciliation only |
| I9 | **Sync policies in data** + an always-on **policy scheduler** with a priority queue, per-source rate limiter and single-flight (§5) | Sources differ and change (Webtrition every 15 min, PAR once a day). A POS rule change is a row change. Forced and UI requests jump the queue but still respect source limits. | Fixed cron per source; hard-coded intervals |
| I10 | **Change feed + webhooks + ETag polling** for endpoints (§5.5) | Validated changes during the day reach labels and signage automatically, by push or cheap poll | Endpoints re-pulling whole menus on a timer |
| I8 | **Postgres** for all three. Playground: one Supabase project with schemas `product`, `etl`, `schedule`. | Matches today's stack. Schemas keep the boundaries real. | Separate databases in the playground |

**Where it runs**

| Piece | Production | Playground |
|---|---|---|
| ETL server | WAND service (always on) + workers | Supabase edge function (`populate-menu-data` grows into it) + `pg_cron` |
| Product database + service request API | WAND service on Postgres | `product` schema + RPC functions standing in for the API |
| Scheduling + validation | WAND service on Postgres | `schedule` schema + edge function |
| Events | Queue or webhook | Trigger + `pg_notify` |
| Policy scheduler, queue, rate limiter | ETL workers (always on) | `pg_cron` every minute reading `source_sync_status.next_due_at` + a jobs table |
| Change feed dispatch (webhooks) | Worker with retries | Edge function on a `pg_cron` tick |
| Nightly / rollover / retention | Scheduled job (Airflow allowed here) | `pg_cron` |

**Why not Airflow for the core.** Airflow is a batch orchestrator. Most of this system is a person or a
device asking for an answer in seconds (validate today, fetch an uncached week, force a refresh), and an
Airflow run takes seconds to minutes to start and returns nothing to the caller. Validating every store
every 15 minutes is about 96 tiny runs per store per day, which Airflow's scheduler isn't built for.
Per-source rules (PAR once a day, forced pulls that still respect quotas, single-flight) don't map onto
pools and priority weights, and policies that change at runtime fight DAGs defined in code. The core
runs on an always-on service with a durable job queue (Postgres-backed such as pg-boss or Graphile
Worker, or SQS / Redis). Airflow is acceptable only for the light scheduled batch: the nightly template
check, seeding, the Saturday rollover and retention.

## 4. Life of a menu item

This section is the core of the design for Webtrition targets: what the scheduler sees for a date,
when a scheduled item becomes a real menu item, and how the link holds while it does.

### 4.1 Who answers "what is on the menu"

| Target | Primary input for a date | Product database role |
|---|---|---|
| **Webtrition** | The **validation response**: that date's Webtrition menu items, from the ETL (§5) | Enrichment (site and company values, translations, POS price), the identity (the variant) that carries an item across dates, and the fallback when there's no response for the date |
| **Retail** | The product database (`location_products`, categories) | Primary |

So for a Webtrition label, the items offered for Tuesday lunch are the menu items Webtrition has for
that Tuesday and meal period, shown with their WAND values. Searching the product database adds
anything else, shown as not on that day's menu.

### 4.2 Kinds of item in a schedule

| Kind | What it is | Stored where |
|---|---|---|
| **Menu item** | Webtrition's item for one date, daypart (meal period) and station (`menu_item_id`) | ETL day cache, short-lived (§10) |
| **Variant** | A product (MRN + portion) served at one station in one daypart; its own name, price and overrides, inheriting the rest from the product | `product_variants`, kept with the product |
| **Scheduled item** | "This variant (MRN + portion + station + daypart), on this target's daypart page, on this day." One row per day: Every day is seven (D66) | `scheduled_items`; never holds a menu item id |
| **Variant day link** | A variant matched to that date's menu item, with its state. Shared by every scheduled item with that variant on that date (D67) | `variant_day_links`, one row per variant per date |

**One scheduled item per day (D66).** Webtrition has one menu item per date, meal period and station,
so the schedule keeps one scheduled item per day: adding an item on Tuesday stores Tuesday's scheduled
item and nothing for the other days. The scheduled item's variant and its date find its menu item
(§4.4). This was called a *placement* before v2.7; in Operator Hub, placement means where a label sits.

### 4.3 States of a scheduled item on its date

```mermaid
stateDiagram-v2
  [*] --> planned: scheduled on a date with no response yet
  planned --> linked: date's menu items arrive and match
  planned --> missing: date's menu items arrive, no match
  linked --> missing: item removed, or moved to another station / daypart / portion
  missing --> linked: item comes back
  linked --> linked: re-validated (new menu_item_id if Webtrition changed it)
```

| Link state | Meaning |
|---|---|
| `planned` | Scheduled on a date with no Webtrition menu items yet. Either Webtrition **hasn't published** the date (past the active template's end date, or the next template isn't set up yet), or the date **hasn't been fetched** (freshness `unvalidated`). Not a menu item yet; it links by itself if the date's menu, when it arrives, includes it. |
| `linked` | Matched by the variant (MRN + portion + station + daypart) to that date's menu item, bound to its `menu_item_id` |
| `missing` | Webtrition answered for the date and has no match |

The state belongs to the variant on that date (`variant_day_links`), so every scheduled item with that
variant on that date has the same state. Each link also carries its freshness from §5.3 (`validated`,
`stale`, `unvalidated`, `limited`), taken from when that date was last fetched.

**Day states.** Each scheduled item has a `state` for its day:

| State | Shows on its day when | Notes |
|---|---|---|
| `auto` | Its variant's link for the date is `linked` (it follows the source) | The default. An Auto item on a day the source doesn't serve it is `missing` and doesn't show; it starts showing if the source adds it |
| `on` | Always; flagged when the link is `missing` | Set by a person ("show it anyway"). Custom and retail items have no link and are always `on` |
| `hidden` | Never | Suggested items only: keeps one off that day's suggestions or, for a retail category fill, off the page |

Turning a day off for an item a person added deletes that day's scheduled item; nothing is stored for it.

**No pretend menus (D59).** For a date Webtrition hasn't published, the system never offers a predicted
menu. The seeded cycle belongs to the current template, and the next template may be completely
different, so projecting it forward would suggest a menu that doesn't exist. Instead the UI says the date
isn't published yet, the pick list falls back to product search, and each product's usual weekdays and
meal periods (from `location_products`) are shown only as a hint.

**Expected days (D78).** Inside a menu's own active range, a repeating menu can be shown ahead
as `expected` until Webtrition is asked about the date (§5.8). Nothing is expected past the menu's end
date, so the rule above still holds there.

How a date counts as not published: Webtrition answers for the store and date with no menu data (it
returns no items, or its "no menu data" error), **and a second check agrees** (§5.8: a timeout can look
like an empty day). The ETL records the day as `not_published` in `source_menu_days` and re-checks it on the normal planning and validation schedule, so the date starts
linking as soon as Webtrition publishes it.

### 4.4 How the link stays in place

- A scheduled item holds its **day** and its **variant**: the product (MRN + portion) at one station in one
  daypart. It never holds a menu item id. Its date is the week's start plus its day; a Core Menu item
  has a weekday only.
- The match is stored **once per variant and date** (`variant_day_links`), not per scheduled item. Three
  targets carrying the Grill + Lunch Chicken Tenders on Dec 15 read the same link row.
- Every time a date's menu items are fetched (opening the week, a forced refresh, here-and-now
  validation, the date entering this week or next), each variant scheduled at the store on that date
  (from a week's own schedule, a recurring week or the Core Menu, §4.7) is matched again and its
  `variant_day_links` row is written.
- `planned` becomes `linked` by itself when the date's menu items arrive. Nobody re-adds anything.
- A scheduled item is one day, so it has one link: its variant on its date.
- The Core Menu is **followed by reference**: weeks that follow it hold no copies. A Core Menu item
  (Tuesday) is read against any Tuesday's date and finds that date's link by its variant. Copying a week
  and recurring copy **scheduled items** (new ids), never links. Links are always made for actual dates.
- If Webtrition moves the item to another station, daypart or portion, that date becomes `missing` (a
  different portion is a different product; a different station + daypart is a different variant). The link records a `moved_to` hint (the
  variant it now appears as) so the UI can offer the swap in one click; it never relinks by itself.
- Two portions of a recipe are two products, each with its own variants, so they never compete for one
  link (D64).
- On the day, an Auto scheduled item that's `missing` doesn't show (it follows the source); one forced On
  still shows, flagged.

### 4.5 Example: Chicken Tenders, three weeks out

1. **Seed.** The cycle seed made a projection for MRN 13404, portion "1 each", with a variant for
   Grill + Lunch. The store's product set knows that variant is usually served Monday to Friday.
2. **Plan.** On Nov 25 a manager opens the week of Dec 13. Nothing is cached, so the scheduler asks the
   ETL for Dec 13–19 (an on-demand pull, §5.1). Webtrition has published those dates, so the lunch list
   is that response. The manager adds Chicken Tenders to the Grill label's lunch page for Tuesday; the
   Grill + Lunch variant is chosen for them because that's the page's daypart and the only station serving it. One
   scheduled item is stored, for Tuesday only; the Grill + Lunch link for Dec 15 is `linked` to that
   day's menu item. Had the manager added them in Every day, seven scheduled items (Sunday to Saturday,
   Auto) would be stored, and the Saturday one would be `missing` and not show while Grill doesn't serve
   them on Saturdays. The fetched days are dropped from the cache once stale; the scheduled item and link stay.
   - If Webtrition hadn't published Dec 13–19 yet (say they fall after the current template's end
     date), the week would say so. There'd be no menu list; the manager would find Chicken Tenders in
     product search (its usual days, Mon–Fri at lunch, shown as a hint), and the Dec 15 link would be
     `planned` until Webtrition publishes that date.
3. **Approach.** When the week of Dec 13 becomes next week, opening it re-fetches the dates and
   re-matches. The link updates if Webtrition changed the menu item id.
4. **The day.** On Dec 15 here-and-now validation runs every 15 minutes. The link stays `linked` and
   `validated`; the label shows the item. If Webtrition removes it at 11:00, the link turns `missing`,
   the resolved menu changes, the change feed records it and the label updates.
5. **After.** The scheduled item and the links for its dates are kept for 8 weeks, then purged (§10).

### 4.6 How a weekly menu is stored: Webtrition and custom items together

A week holds only *scheduled items*: which product goes where, one row per day. Names, prices and nutrition
are never copied into a week, so every read gets current values, and a week stays small.

**Example:** the Grill Station label's lunch page for the week of Dec 13 holds a Webtrition item and a
custom item.

| Row | Table | Holds | Size |
|---|---|---|---|
| The week | `menu_weeks` | target, `week_start = 2026-12-13`, origin (Core Menu / copy / recurring), `edited` | ~150 B |
| Chicken Tenders, Tuesday | `scheduled_items` | day 2 (Tuesday), product id (company projection for MRN 13404, portion "1 each"), variant Grill + Lunch, state `auto` (follow Webtrition), sort keys, any this-day override | ~250 B |
| Grill + Lunch Chicken Tenders, Dec 15 | `variant_day_links` | `linked`, menu item id for that date, when the date was fetched; shared with every target that has it that day | ~80 B |
| Soup of the Day, Mon–Fri | `scheduled_items` | five rows, one per day: product id (company custom projection), no meal period, state `on` | ~5 × 250 B |
| Soup of the Day links | none | Custom and retail items have no source dates, so no links; always available | 0 |

- **Values at read time.** Chicken Tenders gets its name and price from that day's Webtrition menu item
  (validation response), then the Grill + Lunch variant's values, then the product's company and store values from the product database, then any
  this-day override. Soup of the Day gets everything from the product database. A retail item works the
  same way, with its POS price harvested per the POS sync policy.
- **Core Menu** items are stored once under the target's Core Menu row, one per weekday, with no
  dates. Weeks that follow the Core Menu have **no row and no copies**; reading any date in them
  resolves straight from these scheduled items (§4.7). A retail menu that never changes is one set of
  scheduled items, kept forever.
- **Size:** a target's page is a few kilobytes a week; 50 targets is a few MB a week of scheduled items,
  plus links for Webtrition variants only, shared across targets (§10.2).
- **Updates:** because only identities are stored, a product edit or a new validation result changes
  what every week shows the next time it's resolved: at once for today through next week (events), and
  on access for later weeks (§5.6). Past days are read from what was shown (§9, `shown_menus`).
- **Days that follow another meal period.** A scheduled item can follow a different Webtrition meal period
  than its page (`follows_meal_period_id`): a Brunch item on the Breakfast page shows on the days Brunch
  offers it.
- **Hidden suggestions.** Dismissing a suggested item stores that day's scheduled item with
  `state = 'hidden'` (seven of them when removed in Every day), so
  it isn't suggested again that week.

### 4.7 Which scheduled items apply to a date: Core Menu, recurring and edited weeks

For a target and a date, the scheduler takes the first that exists:

1. **The week's own schedule**: a `menu_weeks` row for that week (`kind = 'week'`). It exists only
   when someone edited that week (an Override), copied or pasted into it, or a recurring week was
   applied to it.
2. **A recurring week that lands on it**: a week marked to repeat every N weeks from its start date,
   until its optional end date. On first access to a week it lands on, its scheduled items are copied into a
   new week row for that week (new items for the new week, per the original requirement), with
   `origin = 'recurring'` and `edited = false`.
3. **The Core Menu**, by reference. No row, no copies.

| | Core Menu | A week set to repeat |
|---|---|---|
| What it is | The base for any week with no schedule of its own | A real, dated week that repeats every N weeks from its start date, until an optional end date |
| Dates | None; days of the week only | Starts on a date; can alternate (every 2 weeks, a rotation) |
| Its items | Special items, stored once | Each occurrence gets new items for its week (copied on first access) |
| Later edits to the original | Apply at once to every week that follows it | Reach occurrences that are still unedited (`edited = false`) |
| Precedence | Lowest: used when nothing else applies | Beats the Core Menu on the weeks it lands on |
| Best for | A menu that basically never changes (a retail brand) | Rotations, or "from Jan 4, every week is this" while the Core Menu stays the fallback |

Editing a week that follows the Core Menu creates its row and copies the Core Menu's scheduled items
into it, then applies the edit; from then on it's an Override and stops following the Core Menu.

### 4.8 Days: adding, Every day and turning a day off

Each scheduled item is one day (D66). What people do on a week maps to rows like this:

| Action | Stored |
|---|---|
| Add on one day (Tuesday) | One scheduled item for Tuesday, `auto` (or `on` when the source doesn't offer it that day: "Add anyway"). Nothing for the other days |
| Add in Every day | Seven scheduled items, Sunday to Saturday, all `auto`, including days the source doesn't serve it yet (they show if it does later) |
| Add the same item on another day | That day's scheduled item. The items on other days are untouched |
| Turn a day on ("show it anyway") | That day's item gets `state = 'on'` (created if it doesn't exist) |
| Turn a day off | That day's item is deleted. For an item that came from a suggestion or a category fill it's kept with `state = 'hidden'` |
| Remove from the page in Every day | Every day's item for that variant on that page is deleted (suggested or category-filled: `hidden`) |
| Reorder in Every day | The same order is written to each day's items; reordering on one day changes only that day |
| Override a value (this week) | Written to that day's item; in Every day, to each day's item. Values meant for every week are variant or product values (F9) |

- **Every day is a view, not a row.** It groups a page's scheduled items by variant (custom and retail:
  by product) and shows each with its seven days. Where the days differ (state, order, an override),
  it shows Mixed.
- **On other days the item isn't on the page.** An item added on Tuesday has no Wednesday row, so on
  Wednesday it's simply not scheduled: the pick list offers it like any product (on Wednesday's menu,
  or not, per §15.3).
- **No duplicates per day:** a variant (or a custom or retail product) is on a daypart page at most once
  per day (D63).
- **Order per day:** `position` and `source_sort` are on each day's item. The frozen order (F10) is
  already per date.

### 4.9 Active state: who scheduled the item

**An item is scheduled once, in one system (D126).** Which system decides how its active days work:

| Item | Scheduled in | On a page |
|---|---|---|
| Webtrition | Webtrition: someone there already chose its station, daypart and days | It **follows** that schedule |
| Custom and retail | WAND: placing it on a label, menu or daypart page *is* scheduling it | Nothing to follow. It's active where and when it was placed |

Building a menu in Webtrition and placing an item in WAND are the same act, done in different systems. So a custom
item never follows a station or daypart, even when it uses the Webtrition template (§7.8): a template gives it
attributes, not a schedule.

- **A followed item can be placed anywhere.** An All Day item placed on the Breakfast and Lunch pages follows All Day in
  both places: it's active on the days All Day serves it, and each page shows it at that page's time of day. Its row says
  "Follows All Day".
- **It follows its Served at pair,** station and daypart together (§6.4), so changing its station also changes its days.
- **The same item in several places** shares the followed schedule, not the choices: turning it Off on one label or
  day leaves the others alone. On and Off always win for that place and day.
- **A whole menu's days** are set where it's scheduled on a location group (§6.4), not item by item.
- **An item follows; a label takes suggestions.** What a brand or station *suggests* for a label is a different
  subject (§4.10).

**The product shows where it's used (D127).** Since placing is scheduling, the product page is where it all comes together:

- **Used on** lists every label, sign and menu that has the item, with its page, days and weeks. Each opens that place.
- **It can be removed from there:** one place, several, or all, with a confirmation that names them. It's the same edit as
  removing it on the label. Adding still happens on the label or menu, where there's a page and a position to choose.
- A Webtrition item also shows its **Served at** from Webtrition. That's view only, because it's changed in Webtrition.

**Dayparts in detail.**

A page has a daypart; a product has the dayparts its source serves it in, each with its own days. A
scheduled item uses the days of **the daypart it follows** (D70):

| Item on the page | Follows | Stored |
|---|---|---|
| The page's daypart serves it (Lunch product, Lunch page) | The page's daypart | `follows_meal_period_id` null; variant from that daypart |
| Added from another daypart (a Breakfast product on the Lunch page) | That daypart | `follows_meal_period_id` = Breakfast; variant from Breakfast's stations |
| On a page its source doesn't serve, with no follow stored (paste, copy, older items) | Its own source daypart, the first in daypart order, worked out when read | Nothing extra; a save writes it |
| Custom and retail products | Nothing: they have no source days | `state = 'on'` for the days they're on |

- **Auto** shows it on the days the followed daypart serves it; **On** shows it anyway; **Off** deletes
  that day (§4.8). The UI tags a followed item "Follows Breakfast".
- If the source stops sending the followed daypart, the item has no days: it waits as Not available
  until the daypart comes back or someone turns it On.
- **All pages adds to every page, as Every day adds to every day.** One add puts the item on each daypart
  page of the target: on a page whose daypart serves it, as usual; on every other page, following the
  product's own daypart (the one picked in the pick list's daypart choice when it's one of the
  product's, else one with no page on the target, such as All Day, else its first; D73). Pages already holding it are skipped. Its Off / Auto / On in All pages applies to
  every page it's on.
- **A Webtrition product's dayparts aren't set in WAND** (D72). Where a Webtrition product is served comes from its
  schedule, and it isn't a local value (a product's dayparts can't be changed in WAND). Custom products have a Served at entry for every
  daypart, every day, unless someone narrows that (§15.3); where they show is the pages they're on (listed on the product,
  which can also remove it from them). Retail products are offered everywhere.

### 4.10 Suggestions from a brand or station

A label can take **suggestions** from a brand or a station on a daypart page (D104). A person chooses what each
label shows, while reviewing the labels (D106); nothing goes on a label because a rule put it there. A sign can do
the same, or fill by its menu's position rules where someone set them up (§6.4, D125). It's a suggestion rule in `menu_autofill_rules`, `kind` `brand` or `source`.

**Why not fill automatically.** Take a pizza brand with three labels. Its station serves three pizzas and a side of
marinara, and all four belong to the brand. The labels should show the pizzas, a different one each, and never
the marinara. Nothing in the source reliably says which items deserve a label, or which label each belongs on. Some
sites keep sides in a station of their own; others don't.

- **What's suggested:** what the brand or station serves that day in that daypart, in the brand's station order
  (§6.2), then Webtrition's sort order. Stations the brand hides are left out.
- **Choosing is deliberate.** Opening or reviewing a label never adds anything. The person picks items, and the
  choices are pending changes until saved, like any other edit.
- **Already on another label.** A suggestion that's on another label using the same brand or station, that day
  and daypart, says so and moves below the ones that aren't. It can still be picked: two labels for one item is
  sometimes right.
- **Not wanted.** Dismissing a suggestion (the marinara) keeps it off that label's suggestions (`hidden`, §4.3).
- **Once chosen, it's an ordinary scheduled item.** It follows its variant's days, and survives renames and new
  menus (§6.1).
- **When the menu changes,** new items appear as suggestions and the label is marked as having some to review. The
  label doesn't change until a person chooses.
- **Nothing served** is normal for a brand that comes and goes: no suggestions, and no warning.
- **Stations need no brand.** Suggestions from a station work for sites that have no brands at all.

Suggestions are worked out when the page is opened, not stored. Filling labels automatically is still being thought
through (P13). The choices people make here will show which rules would have been right.

## 5. Freshness and sync strategy

This is the core of the system: how single-day validation, UI requests for uncached dates, forced
refreshes and source limits fit together, and how validated changes reach endpoints.

### 5.1 Four kinds of data request

| Request | Example | Granularity | Served from | Speed target |
|---|---|---|---|---|
| **Here and now** (validation) | Is today's lunch still right? | **1 day** (today; tomorrow near close) | Source, on the store's sync policy (Webtrition about every 15 min) | Background; endpoints never wait |
| **Planning** (this week, next week) | Opening next week in the UI | 7 days, one day per call | Day cache, pre-built overnight and refreshed when opened if older than its max age | Cache: instant |
| **Future, not cached** | Opening a week 3 weeks out | The requested days | Source on demand, single-flight; kept briefly | One call per day (seconds); UI shows `expected` items or a building message (§5.8) |
| **Force fresh** | "Refresh now" in the UI, or an operator call | The requested days | Source now, bypassing the cache, **if the source policy allows it** | One source call; if not allowed, answer with the last sync time and when the next is allowed |

Seeding a cycle (F1) is a fifth, bulk kind, and it runs only **at setup and when Webtrition activates a
new menu template**. After the first seed, keeping seed data current matters little: menu item
validation (here and now, plus UI interaction) catches nearly every change, and a person can update a
single projection on demand (F9b) when they need to see a recipe change.

### 5.2 Sync policy per source and store

Every source and store has a policy, because sources differ and change (Webtrition can be pulled every
few minutes; PAR POS allows one sync a day; a POS may raise or lower its limits).

| Setting | Meaning | Webtrition | PAR POS (example) |
|---|---|---|---|
| `validate_every` | How often "here and now" runs | 15 min | 1 day |
| `validate_days` | Days each validation pulls | 1 (today) | full catalog |
| `max_age` | Older than this, data counts as **stale** | 30 min | 26 h |
| `min_interval` | Shortest gap the source allows between pulls | none | 24 h |
| `daily_quota` | Pulls per day the source allows | none | 1 |
| `force_allowed` | Can a person force a pull | yes | only if quota left |
| `window` | Hours when validation runs (store hours plus lead time) | open − 1 h to close | overnight |

Policies live in data (`source_sync_policies`, §8), so a POS rule change is a row change, not a deploy.
Attributes that need faster change detection (out of stock) can only be as fresh as the source allows;
the policy states that honestly.

### 5.3 Validation states

Every resolved item carries how trustworthy its data is:

| State | Meaning | Shown and used? |
|---|---|---|
| `validated` | Source data younger than `max_age` | Yes |
| `stale` | Source data older than `max_age` (source down, quota used) | Yes, flagged; validation keeps retrying per policy |
| `unvalidated` | No source data for that day yet (future date not fetched, new store) | Yes, from `location_products`; flagged. The link state is `planned` (§4.3) |
| `limited` | A forced refresh was refused by the source policy | Yes; the UI says when the next pull is allowed |
| `expected` | Not asked yet, but the menu's stored dates say the item should be served (§5.8, D78) | In planning views only, labeled Expected. The link state stays `planned`, so an Auto item doesn't show on an endpoint because of it |

Rule: **endpoints always get something.** A source outage downgrades the state, never empties a menu.
Validation still runs on its requirement and upgrades the state when the source returns.

### 5.4 Patterns

- **Day-level cache.** Source data is cached per store, source and service date (`source_menu_days`).
  A 1-day validation replaces one day; a week is built from seven one-day calls, each saved as it arrives. Each day row has its own `fetched_at`,
  so freshness is per day.
- **Policy scheduler.** An always-on worker keeps `next_due_at` per store and source, and queues
  validation when due (inside the window, outside the quota limits). No DAGs.
- **Priority queue.** Order: forced (a person is waiting) → UI open of an uncached date → here-and-now
  validation → planning warm-up → seeding. A per-source rate limiter enforces `min_interval` and
  `daily_quota` for every job, forced ones included.
- **Single-flight.** Concurrent requests for the same store, source and day share one source call.
- **Stale-while-revalidate.** Reads return the cache at once with its state; if it's past `max_age`, a
  refresh is queued. Only force-fresh and uncached-date requests wait for the source, with a timeout
  that falls back to `stale` / `unvalidated`.
- **Short-lived future days.** Days fetched for a future week stay cached until they're older than
  `max_age` or fall outside this week and next; then they're dropped. Webtrition days are never kept
  long.
- **Change detection by hash.** Each day row stores a payload hash. Same hash: only `fetched_at`
  moves. Different hash: upsert projections, rebuild `location_products`, emit `product.changed` /
  `menu.source_changed`, and re-resolve affected menus.

How a request for source data is answered:

```mermaid
flowchart TD
  R[Request for a store, source and days] --> M{Mode}
  M -- cached --> C{Day in cache?}
  C -- yes, fresh --> V[Return: validated]
  C -- yes, past max age --> S[Return: stale<br/>queue warm job]
  C -- no --> U[Queue ui_uncached job<br/>wait up to ~5 s]
  U -- done in time --> V
  U -- timeout or failure --> N[Return: unvalidated<br/>from location products]
  M -- fresh --> F{Policy allows a pull now?}
  F -- yes --> P[Run force job first<br/>single-flight] --> V
  F -- no --> L[Return: limited<br/>last ok + next allowed]
```

### 5.5 Getting changes to endpoints

Validated changes must reach labels, signage and other endpoints automatically, ad hoc, during the day.

1. A re-resolve (F6) that produces a new hash for a target / day / daypart writes a row to
   **`menu_change_feed`** (a sequence number, target, date, daypart, hash).
2. **Push:** a dispatcher sends each change to subscribed webhooks (`endpoint_subscriptions`), with
   retries and backoff. The AIMS push is one such subscriber.
3. **Poll:** endpoints that poll call `GET /menus?target&date&daypart` with `If-None-Match` (the hash
   as ETag) and get `304` when nothing changed, or `GET /changes?since=<seq>` for everything since
   their last sequence.
4. Only today's changes are pushed during the day; future-day changes are delivered when they enter
   the push window (or by poll).

### 5.6 What refreshes when a menu is viewed or read by API

The UI and the API get the same answer for the same date. What happens depends on the date:

| Date | Viewed in the UI | Read by API (`GET /menus`, `GET /targets/{id}/weeks/…`) | Stored |
|---|---|---|---|
| **Past days** | Read-only, from `shown_menus` (what was actually sent), with scheduled items and links for context | Same, from `shown_menus` | `shown_menus`, scheduled items and links for 8 weeks |
| **Today** | Cached menu; validated every 15 min (policy) in the background; changes pushed as they happen | Cached menu with ETag / `304`; freshness state per item | `resolved_menus` |
| **Rest of this week and next week** | Cached menu at once; if the dates are past `max_age`, a refresh is queued and the view updates when it lands | Same as the UI: cache at once, refresh queued if stale, freshness state per item | `resolved_menus` |
| **Further out** | Dates pulled on demand (short wait), then resolved | **Resolved on demand** like the UI (F13); not stored as a cached menu | Scheduled items and links only; pulled days dropped once past `max_age` |
| **Any date, forced** | "Refresh now": pull now if the policy allows, else `limited` | `POST /refresh` then read | As above |

- **Custom and retail items** need no source pull: they resolve from the product database on every
  read, so they're always current. Their product edits reach today through next week right away
  (`product.changed`) and later weeks on access.
- **Mixed pages** resolve both kinds together; a slow Webtrition pull never blocks custom items (they
  resolve at once; Webtrition items fall back to `stale` / `unvalidated` if the pull times out).

### 5.7 Compute on change, look up on read

Resolving a menu (choosing scheduled items, matching links, layering values, ordering) is the expensive
step. It runs **when something changes**, and its result is stored. Requests from devices and the API
are key lookups of stored rows; they compute only for dates outside the stored window.

| Data | Written when | Read by | Computed per request? |
|---|---|---|---|
| Scheduled items, Core Menu | A person edits a schedule | Resolving | No |
| Webtrition day cache | Every validation pull (no change = only `fetched_at` updates) | Resolving | No |
| Variant day links | A date's menu items are fetched and matched (once per variant and date) | Resolving, UI, support | No |
| Store product set (`location_products`) | A product, link, override or harvested value changes | Resolving, search | No |
| Resolved menus, today through next week | Re-resolved and written only when the result changes | Devices, API, UI | **No: key lookup** |
| What was shown (`shown_menus`) | Each version sent | Past days, audit | No |
| Change feed | Each changed resolved menu | Webhooks, polling | No |
| Offline packages | Rebuilt when any input changes (F14) | Offline devices | **No: lookup by version** |
| Dates after next week | Not stored as resolved menus | UI, API | **Yes**, then held in a short-lived memory cache (Redis) until the data passes `max_age` |
| Multi-day responses | Assembled from stored resolved-menu rows | Devices, API | Assembly only, no resolving |

Why: reads far outnumber changes (250,000 targets polling each minute is ~4,000 requests a second,
while a Webtrition day changes a few times); writes stay small (a store's ~96 daily validations are
almost all "no change"); stored rows keep answering when a source is down.

### 5.8 Webtrition workflows and the site list

**The playground is the reference for how menu data is used** (screens, scheduling, Served at), **not for how
it's fetched** (D85). Its loading code was a stand-in; build fetching, caching and refreshing from this section.

Webtrition data comes in through three separate workflows, so a slow or failed call in one never blocks
the others (D74).

| Workflow | Runs | Keeps |
|---|---|---|
| **Product list** (F1, F1b) | At setup, when a menu template becomes active, found by the menu list check (below) | Products, their variants, and the dates each variant is offered (`variant_offered_days`) |
| **Week build** (F2b) | Overnight for this week and next; on demand for later weeks | Slim dated rows, this week and next (`source_menu_items`) |
| **Validation** (F2) | Today on the store's policy; other days when someone opens or uses them | Nothing new: it corrects the week build, one day at a time |

**The first load is the only slow one (D75).** This week and next are pre-built overnight, then validated
when someone uses them. If a week isn't ready, the UI says "Building your menu" and shows each day as it
arrives.

**Route: Compass direct for everything (D89).** `GET /v3/business_units/{unitId}/menu_items` for items and
`.../locations/{locationId}/menu_templates` for the menu list. The ETL keeps its own copy, so no other cache
is needed. Measured at one lab store on 2026-12-24: about 4–6 s a day live, about 0.25 MB without
allergens, nutrients and icons, about 4 MB with them. Failures come back as errors, after about 30 s when it
stalls. Compass's keys are held as server secrets in Supabase (later AWS), never in a browser, a table or a log.

WAND's own routes are not used:

| Route | Why not |
|---|---|
| `GET /client/v2/menuitems` (cached, one combined row per item) | Merges portions served at the same station and meal, silently leaves out days that aren't cached, and hides failures as empty days |
| `POST /client/wds` (the players' call) | Not cached, slower, and a timeout can look like a success with no items |
| `GET /client/menuitems` (cached 24 h, every item separate) | Not needed while the ETL keeps its own copy. The fallback if direct access is ever lost |


**Rules for every Webtrition call (D76, D77)**

- **One store, one day per job**, two or three at a time. Multi-day requests fail at some stores. Only a
  failed day is retried.
- **An empty day is not believed the first time.** It never replaces a saved day, and is never recorded
  as `not_published`, until a second check agrees.
- A paged response is saved only when the number of items received matches the total it reports. Compass sends
  1,000 items unless asked for more, and one lab store day had 3,114, so ask for up to 10,000 (D145).
- **Compass can stall for about 30 s and then return an error.** 5 of 28 full-detail days did when read two at a
  time; all worked within two more tries. Try a failed day up to three times.
- **Validation asks for the light response and compares it (D147).** It leaves out allergens, nutrition and icons and has
  everything else, including Webtrition's update date for the item. Full detail is fetched only for new or changed items,
  by asking for just their station; with news at more than three stations, the whole day is read. At the lab store: 199 KB
  light, 1,090 KB full, 34 KB for one station.
- **A new item isn't saved until its full detail arrives**, so it never looks as if it has no allergens.
- **Items that look the same keep their saved details until the overnight build**, which reads every day in full. Recipes
  change slowly; Refresh now reads full detail when someone knows one was just corrected.

**Menu list check (D83, D84).** The store's menu templates say which menus exist and when they run. The
request is always made **direct to Compass**: WAND's copy is cached for 24 hours, so it could hide a new menu
for a day. At the lab store it took 0.3–0.7 s and 40 KB, small enough to run often.

- **When:** with every validation run (about every 15 minutes in the store's window), when someone
  opens a week, on Refresh now, and when a site is switched on. Openings within a minute share one check.
- **A new menu is loaded as soon as it's seen.** Its product list is read ahead of other background work:
  days in this week and next first, then the rest of its rotation. Items can be scheduled as each day arrives.
- **No assumed schedule (D90).** People create and replace menus whenever they choose. Nothing depends on how
  often menus change or how long they run; only the dates each menu has.
- A menu can be listed before it starts (seen at a real store), so its items can be scheduled ahead. A change
  to a menu's start or end date reloads it.
- **A menu that disappears** needs a second check that agrees before its products are archived (§10.5).
- **An item added to an existing menu** doesn't change the menu list. It's found when its day is validated:
  today on the policy, other days when someone opens the week or presses Refresh now.

**Refresh now and opening a later week.** Both check the menu list first, then validate the days on screen
direct with Compass. Items already saved stay visible while that runs.

**Expected days (D78).** The product list stores dates, not menu items. For a date nobody has
asked Webtrition about, a variant is expected when it was offered on the matching day of the menu's
rotation (`rotation_days`), and only between the menu's start and end dates. Validation then confirms,
adds or removes items. In the test, seven-day menus repeated exactly until their end date, but one menu
served nothing on a holiday, which is why expected days always need validation.

**Site list (D80).** Nothing in this section runs for a store unless it's switched on in the site list.

- **Admin** has the page: the stores with Webtrition settings under the open concept, company or store, each with
  an Enable beta button, its last request and any error. Only people with Admin access can switch a site.
- **The list is the stores' WAND integration settings, read live (D139).** Nothing is copied or synced: only stores
  someone has switched are saved, with their unit and location numbers. A store missing either number is listed
  but can't be switched on. There's no list for all of WAND, because the settings are read one concept at a time.
- When a site is switched on, the server reads its numbers from WAND again; it doesn't trust the page's.
- The ETL checks the list itself before each job; hiding a button isn't enough.
- **One site is switched on during the build stage**, and the ETL refuses a second (`max_enabled_sites`).
- Switching a site off stops its jobs and keeps its data. Who switched it, and when, is recorded.
- **Request history (D140).** Every Webtrition request made for a site is kept for 30 days: when, what or who
  started it, the menu day, the result with a reason, items received against the total, time and size. Switch
  changes are kept for good. It never holds menu content, keys or sign-in tokens.
- **Test request:** fetches and checks one day for the site that's switched on, and records the result. It
  saves no menu items.

**Retention (D86).** The product policy in §10.5 applies unchanged; the workflows add only short-lived data.

| Data | Kept |
|---|---|
| Products and their Served at entries | While an active or upcoming menu contains them. Then **7 days** of Archiving soon, archived unless in use, and purged after **30 days, or 366 days if they have edits** (§10.5, P12) |
| Dates offered | One cycle of each active or upcoming menu; deleted when the menu ends |
| Built weeks (dated menu items) | This week and next; past days are dropped |
| Later weeks someone opened | Until older than `max_age`, then fetched again when opened |
| Expected days | Never stored; worked out from the dates offered |
| Schedules and what was shown | 8 weeks back (§10.1) |
| Request history (`etl_runs`) | 30 days; switch changes (`etl_site_changes`) for good |

- **Archiving needs proof.** A failed or empty menu list check changes nothing; a menu has to be missing in two
  checks before its products are archived. Products in use are never archived by themselves (§10.6).
- **A menu that never serves anything adds no products**, because products come from the items it serves, not
  from the menu list. This keeps out the catalog's old and unserved rows.
- **Only the menu list decides (D88).** A product is archived when no active or upcoming menu contains it, never
  because it wasn't served for some days or a cycle. An item dropped from a menu that keeps running stays
  active until that menu ends, or until someone archives it by hand. It isn't offered on days Webtrition
  no longer serves it.
- **A site that's switched off** archives nothing, because its menus aren't being checked. Its dated menu
  items still expire, and products already archived are still purged on time.

**Growing past the first site (D81).** The build stage runs on Supabase. The platform moves to AWS before
all Webtrition stores are switched on (about 150 have settings today). Keep menu logic in plain code,
apart from Supabase-only features (Cron, Queues, Realtime), so only those parts are replaced.

## 6. Concepts and identities

| Term | Meaning |
|---|---|
| **Projection** | A WAND product over one or more linked sources plus local overrides (the DoorDash / Grubhub model). Every item on a menu is a projection. |
| **Link** | A projection's connection to a source item, in priority order (1 = primary). |
| **Attribute** | A standard WAND value name, such as `calories`, whatever each source calls it (§7.8). |
| **Item template** | Which attributes a kind of item has, and how they are displayed (§7.8). |
| **Combo** | An item whose parts are all included, such as a salad with its dressing (§7.10) |
| **Option** | A part someone chooses, or that can be added or left out: a size, a flavor, bacon. A POS calls it a modifier (§7.10) |
| **Attribute map** | Per source type: which source field fills which WAND attribute. Changing POS means using another map, not changing products. |
| **Location products** | A store's full, resolved product set. Always available. |
| **Target** | Something that shows a menu: a smart label or a signage menu zone. |
| **Core Menu** | A target's base week. Days of the week only, no dates. Called the Default Week until version 2.25; code, API paths and stored values keep `default`. |
| **Week** | A target's schedule for one real week (Sunday to Saturday). It follows the Core Menu until someone edits it. |
| **Validation cache** | Dated Webtrition menu items, held by the ETL per day (§5, §10) |
| **Validation response** | What the ETL returns for a store and dates: that day's menu items and their freshness. For Webtrition it is what the scheduler works from (§4) |
| **Scheduled item** | A product (Webtrition: its variant) on a target's daypart page for **one day** (`scheduled_items`); Every day is seven. Called a *placement* before v2.7 |
| **Location group** | A physical place in a store and the devices in it: grill station, drive-thru. Called a placement or cluster in WAND today; people see "Serving area" (§6.4) |
| **Menu** | A set of items shown together with one look, such as Burgers or Drinks (§6.4) |
| **Position** | A spot on a menu, such as Sides (§6.4) |
| **Meal station** | Webtrition's grouping of items: a category that can infer the brand, menu and position (§6.4) |
| **Served at** | How the UI shows variants: meal station + daypart, or location group + daypart for retail (§6.4, §15.6) |
| **Variant day link** | A variant matched to one date's menu item, with a link state (§4.3); shared by every scheduled item with that variant that day (`variant_day_links`) |
| **Staging catalog** | What a POS sends that no one has mapped yet |
| **Lab store** | A store a concept uses to set up and map POS catalogs |

| Thing | Identity | Lives in |
|---|---|---|
| Webtrition menu item (one day) | Webtrition `id`, unique per date × meal period × station | Validation cache only |
| Webtrition projection | `(company, mrn, portion)`: each portion is its own product; portions of one MRN share a `family_key` | Product database (`products`) |
| Webtrition combo | Its name together with its parts (`combo_key`), because Webtrition gives a combo no recipe number | Product database (`products`) |
| Webtrition variant | `(product, station, daypart)`: the product at one meal station in one daypart (Webtrition meal period); station and daypart always go together | Product database (`product_variants`); scheduled items point to it |
| Webtrition item across days | The variant: `(mrn, portion, station, daypart)` | Scheduled items (one per day); matched per date into `variant_day_links` |
| POS item | `(source_system, external_id)`; ids are **global across a concept**. A size modifier makes its own entry: `external_id = item\|modifier` | Staging catalog, concept maps, links |
| Retail projection | `product_id`, owned by the concept | Product database |

- **Each portion is its own product.** An MRN is a master recipe; each portion of it (cup, bowl) is a
  separate projection. Portions of one MRN share a `family_key` so cards can show the other sizes; the
  family is never used for matching (D64).
- **Station + daypart make the variant.** Each meal station + daypart a product is served at is a
  variant (station A + Lunch, station A + Dinner and station B + Lunch are three variants). Station and
  daypart are always joined: neither exists without the other. A product served at one station in one
  daypart has one variant.
- **Variants inherit from the product and can override it.** Station A + Lunch can have a different name
  than station B + Lunch. An edit made on the product applies to every variant that doesn't override that
  attribute; an edit made on a variant applies only there.
- **Sizes from other sources too.** When a POS sends one item with size modifiers (fountain drink small,
  medium, large), the ETL makes one projection per size, linked by item + modifier, sharing a
  `family_key`. This happens in processing, not in the UI (D65).
- **Every Webtrition scheduled item names a variant.** That is what tells scheduling which menu item it
  stands for (D60–D62).

### 6.1 Matching across menus

Webtrition gives every meal period and station a **new ID in every menu**, even when the names are the same.
At one real store, "flame - daily features" for Lunch had a different ID in each menu that replaced the
last. IDs can't identify a variant.

**An item is matched by its product and its variant (D91):**

| Part | Compared by |
|---|---|
| Product | Recipe number (MRN) + portion. Never by product name: names are edited, and another recipe with the same name can have different allergens |
| Variant ("Served at") | Station + daypart, **by name** |

- Names are compared without regard to capitals, punctuation or extra spaces (`name_key`), so "Chef Pick's"
  and "Chef Picks" are the same place.
- Each station and daypart name gets a **WAND place ID** (`menu_places`). Everywhere in this document,
  `station_id` and `meal_period_id` mean that ID. Webtrition's own IDs are kept in `source_place_ids` and
  only used to read a day's items.
- **Within one menu, the ID decides; across menus, the name does (D98).** For each station or meal period:
  1. If its ID is already known for that menu, it's the same place, whatever it's called now.
  2. If the ID is new, look the name up in `menu_place_names`.
  3. If the name is new too, it's a new place.
- **A station renamed while its menu is running** keeps its ID, so step 1 recognizes it. The place takes the new
  name, and the new name is added to `menu_place_names` beside the old one. Schedules and local prices are
  untouched, and the next menu matches by either name. The menu list check (§5.8) carries station names, so
  a rename is seen within about 15 minutes.
- **If the new name already belongs to another place,** the two aren't merged. The station keeps its place for
  this menu and is flagged for a person to check.
- **If one menu uses a renamed station's old name for a different ID,** that's a new station: it gets its own
  place and takes over the old name.
- When a station is renamed between menus, nothing links the two. Its items show as `missing`, and a person can
  link the new name to the old place.
- **When a new menu replaces an old one,** a scheduled item keeps working if the new menu serves the same
  product at the same variant. Its local names and prices stay. If not, it's `missing` on those dates.
- Auto items still show only on dates the new menu serves them.
- **The same variant twice on one date** happens when two running menus use the same station name, or one menu
  lists an item twice (about 1% of daily items at the two stores checked). It's one item to staff. The day's
  link uses the one **with a price**; if several have one, the menu that started most recently, then the lowest
  sort order (D97).
- **The parts of a combo share one Webtrition item ID, and each shows the combo's price** (D146): a 2 fl oz dressing
  can arrive at $14.00. Each part is kept, with its combo's name and order. The combo is an item of its own and holds
  that price, which is never used as the price of a part (§7.10).
- **A combo is matched by its name and its parts (D151),** then by variant like any item. A name alone isn't enough: a
  combo with the same name and another dressing can have other allergens. When a part changes, it's a new combo; the old
  one shows as `missing`, and a person can link the two.

### 6.2 Brands

A brand is a named concept inside a location, usually one or more meal stations ("micro concept"). Brands are
part of the menu system (D102), but aren't defined here: **Studio owns them** (`brands`, `brand_overrides`,
`brand_station_rules`), with names, logos, station rules and changes at each level. This platform reads them.

- **A station points to at most one brand.** Studio's matching decides, using the rules as they apply at the
  store: nearest level first, then the most exact rule.
- **The brand belongs to the variant ("Served at"), not the product.** One product can be served by several brands.
- **A brand is always optional.** A station without one is normal: no warning, and nothing is held up.
- **The concept's rules are its approved list and stay strict (D103).** An off-list station name is linked to a
  brand with a rule at the store or company, or a local brand is made there.
- **Suggested, never applied.** Studio lists stations with no brand and suggests one where it can; a person
  confirms. A wrong logo on a sign is worse than none. Off-list names used at many sites are listed for the
  concept to approve if it chooses.
- **A renamed station keeps its brand.** Rules are tried on the current name first, then on the names the place had
  before (`menu_place_names`).

The match is stored per store and place, and worked out again when a brand rule, a local change or a station name
changes.

```sql
create table store_place_brands (            -- which brand a station shows as, at one store
  store_id    uuid not null,
  station_id  int  not null references menu_places,
  brand_id    uuid not null,                 -- Studio's brands.id; no row = no brand
  label       text,                          -- the station's name within the brand, from the rule
  position    int, hidden boolean not null default false,
  matched_at  timestamptz not null,
  primary key (store_id, station_id)
);
```

Where brands show: the logo and name on Served at, a brand filter on products, suggestions (§4.10), and `brand` on
each item in the menu response (§12.4).

### 6.3 Inheritance: one rule everywhere

Anything set at one level and used below it works the same way (D113): product values, brands and their station rules,
source maps, item templates, and per-item source changes.

- **Inherited:** nothing is set here, so the nearest level above supplies it, and its later changes arrive.
- **Locally applied:** set here. It's used here and below.
- **Revert to inherited:** removes what was set here, and the value from above comes back. It's always available.

**What's typed when an item is made is the item's own value (D166),** not a local one, even when a store makes it. So an edit
in Studio reaches the store that made it. Anything that store changes after the item is approved is locally applied, like any
other store's.

Every screen shows which of the two applies and, when inherited, where it comes from. Only the difference is stored, never
a copy of what's above.

**An edit higher up never removes a value applied below it (D115).** A store that renamed an item keeps its name when the
company edits it. So that a correction isn't missed:

- The person editing sees who won't get the change ("12 stores have their own name") and can open that list.
- **Replace local values** is a separate, deliberate choice, with a confirmation that says how many stores change. It
  needs edit rights at the level being edited, and is kept in the edit history so a store can see what it had.

**Price follows the same rule, with no exception (D138).** A price that isn't locally applied inherits. A company or concept
price is used at every station, section and daypart below it, except where someone applied a local price. That includes
stations where Webtrition sends a different price, or none ($0.00): a source's price isn't a local one.

**A Webtrition price should be changed in Webtrition.** It's the system of record for its items (D23), and every store,
station and system that reads it then agrees. A price set in WAND is for the exception. When someone at the company edits
the price of a Webtrition item, the screen says so: "This price comes from Webtrition. Change it there if you can. A price
set here is used at every station, except where a store has set its own."

### 6.4 Places, menus and positions

Four things that are easy to mix up, because a source often packs several into one name (D120):

| | What it is | Burger example (Webtrition) | Snack shop example (retail) |
|---|---|---|---|
| **Location group** | A physical place in the store, with the labels and screens in it | The grill station | Drive-thru, dining room |
| **Menu** | A set of items shown together with one look. It can carry a brand (§6.2) | Burgers on some days, Panini on others | Snacks, Treats, Drinks |
| **Position** | A spot on a menu | Daily specials, Sides | À la carte, Sides, Fountain drinks, Bottled drinks |
| **Category** | How the source groups items. For Webtrition, the **meal station** | "burgers - daily special", "burgers - sides" | The concept's own categories |

**Location groups (D121)** are called placements or clusters in WAND today; in code and in this document they're
`location_groups`, and people see **Serving area** (D123). They organize devices: look and feel, content, and hours
of operation. A drive-thru can run other menus, at other hours, than the dining room. They can nest.

**A location group shows one or more menus, on the days and dayparts each is scheduled** (`location_group_menus`). The
grill station serves burgers on Monday and panini on Tuesday; the place and its screens don't change, the menu does.

**A meal station is a category, not a place (D124).** Its name usually says up to three things: "burgers - sides" is the
Burgers brand, the Burgers menu and the Sides position.

- Studio's station rules (§6.2) already read it this way: the rule finds the brand, and its `label` and `position` say
  where on the menu it goes. The same rule now also names the menu and position.
- "burgers - sides" and "burgers - daily special" look the same, because they share a brand. They sit in different
  positions, and can be served on different days.
- **Inferred, never required.** At one real store only 36 of 69 stations are named this way, covering a third of the
  items. A station like "salad" infers nothing until someone sets its menu and position, and its items still work.

**What decides an item's position,** first that matches: a person placed it there; its type or sub-category, when the
menu has a rule for it ("bottled" goes to Bottled drinks); its category or meal station.

**Categories and rules are never required (D125).** Some users put every item in one bucket, with no categories or station
names to go by. They're fully supported, and work directly:

| Menu | What happens |
|---|---|
| Has positions and rules | On a sign, matching items fill their positions. A person places the rest, and can move any of them |
| Has positions, no rules | A person places each item where it belongs, on the sign or label |
| Has no positions | One list, all items mixed together, in the order a person or the source gives |

- **No rules means no helper logic:** no suggestions, no guesses from item names, and no warnings about items without a
  category or position. The full item list with search is the tool.
- **Where rules exist but don't match an item,** it's listed as not positioned so a person can place it. It isn't put in
  a position by guesswork.
- **Placing an item by hand sticks.** A rule added later doesn't move it.
- **Labels are always filled by a person (D106),** with or without rules.
- A bucket can be organized later, a menu at a time. Nothing has to be redone.

**Where an item's values can differ: Served at (D122).** Served at is one pair, and the only place inside a store where an
item can have another name or price:

| Item | Served at |
|---|---|
| Webtrition | Meal station + daypart, always (§6.1) |
| Custom | **Section** + daypart, working as Webtrition's meal station does. Starts at Any section (§15.3, D129, D135) |
| Retail | Location group + daypart, only where something differs. "All day" is a daypart |

- An item can have another name at the drive-thru than in the dining room, and inherits everything else.
- **Nothing goes deeper:** no values per device, menu or position. A change for one day on one label (§4.3) stays one day.
- A concept can set the drive-thru name for every store. If it locked the attribute (§7.9), only the concept can, here too.
- A label or sign belongs to a location group, so it shows that place's values without anyone choosing them.

**Long and short text are different attributes, not different values.** A sign has room for a full description and a label
doesn't. So an item has a description and a **label description**, as it already has a name and a label name (§7.6), and
the visual design uses the one that fits.

```sql
create table location_groups (               -- a physical place in a store; shown as "Serving area"
  id          uuid primary key,
  store_id    uuid not null references stores,
  parent_id   uuid references location_groups,
  name        text not null,
  place_id    int references menu_places,    -- the concept's shared name for it (Drive-thru), when there is one
  hours       jsonb                          -- null = the store's hours
);

create table menus (                         -- Burgers, Drinks
  id           uuid primary key,
  owner_level  text not null check (owner_level in ('concept','company','store')),
  owner_id     uuid not null,
  name         text not null,
  brand_id     uuid                          -- Studio's brands.id; null = no brand
);

create table menu_positions (                -- Sides, Daily specials
  id       uuid primary key,
  menu_id  uuid not null references menus on delete cascade,
  name     text not null,
  sort     int
);

create table menu_position_rules (           -- what goes in a position
  position_id  uuid not null references menu_positions on delete cascade,
  match_kind   text not null check (match_kind in ('item','type','category','station')),
  match_value  text not null,                -- product id, type or sub-category, category id, station place id
  primary key (position_id, match_kind, match_value)
);

create table location_group_menus (          -- which menus a place shows, and when
  id                 uuid primary key,
  location_group_id  uuid not null references location_groups on delete cascade,
  menu_id            uuid not null references menus,
  days_of_week       smallint not null default 127,  -- bit 0 = Sunday
  daypart_id         uuid references dayparts,       -- null = all day
  start_date         date, end_date date
);
```

## 7. Data model: product database

Postgres. All tables have `created_at` / `updated_at` unless shown otherwise.

### 7.1 Hierarchy

```sql
create table concepts (
  id          uuid primary key,
  name        text not null,
  settings    jsonb not null default '{}'   -- allow_location_brand_edits, allow_make_brand_item
);

create table companies (
  id    uuid primary key,
  name  text not null
);

create table company_concepts (              -- a company can run several concepts
  company_id  uuid references companies,
  concept_id  uuid references concepts,
  primary key (company_id, concept_id)
);

create table stores (
  id          uuid primary key,
  company_id  uuid not null references companies,
  name        text not null,
  timezone    text not null,
  sap_code    text, venue text,             -- Webtrition unit + location
  is_lab      boolean not null default false,  -- a lab store a concept maps from
  settings    jsonb not null default '{}'   -- openDays…
);
```

### 7.2 Projections and links

```sql
create table products (
  id           uuid primary key,
  kind         text not null check (kind in ('webtrition','retail','custom','option')),
                                            -- option: only ever part of another item (§7.10)
  owner_level  text not null check (owner_level in ('concept','company')),
  owner_id     uuid not null,               -- concept for retail, company for webtrition / custom
  mrn          text, portion text,          -- webtrition only; portion '' when none; both null on a combo
  combo_key    text,                        -- webtrition combo only: its name and parts (§6.1)
  template_id  uuid references item_templates,  -- which attributes the item has (§7.8)
  all_dayparts boolean not null default true,  -- custom only: a daypart added later is ticked on Any section;
                                            -- false once someone unticks one there (§15.3)
  size_label   text,                        -- portion or POS size modifier (Cup, Bowl, Large)
  family_key   text,                        -- groups sizes: MRN, or POS parent item id; display only
  name_key     text not null,               -- normalized name, for the name check
  review       text check (review in ('waiting','approved','declined')),  -- custom only (§10.6)
  review_requested_at timestamptz,          -- the latest request; review_requests counts them
  review_requests smallint not null default 0,
  reviewed_by  text, reviewed_at timestamptz, review_note text,  -- why it was declined
  made_at_store uuid references stores,     -- custom made in Operator Hub; null when made in Studio
  all_stores   boolean not null default false,  -- custom only: offered at every store of the company, later ones too;
                                            -- false = only the stores in location_products
  status       text not null default 'active' check (status in ('active','archived','retired')),
                                            -- archived: archived at every store that has it (§10.5); retired: by hand
  first_seen   date, last_seen date,
  created_by   text not null,               -- 'etl', 'seed', or a user id
  check (kind = 'option' or (kind = 'retail') = (owner_level = 'concept')),
  check ((kind = 'custom') = (review is not null)),
  check (kind <> 'webtrition' or (mrn is null) = (combo_key is not null))
);
create unique index on products (owner_id, mrn, portion) where kind = 'webtrition' and mrn is not null;
create unique index on products (owner_id, combo_key)    where combo_key is not null;
create index on products (owner_id, family_key);
create unique index on products (owner_id, name_key)     where kind = 'retail' or all_stores;
                                            -- the service also refuses a second custom name at one store (§10.6)

-- Attributes, item templates, maps per source and per-item changes: §7.8

create table product_links (
  id                 uuid primary key,
  product_id         uuid not null references products,
  priority           int  not null,         -- 1 = primary; API links use store_sources.priority when set
  target             text not null check (target in ('api','product')),
  source_system      int,
  external_id        text,                  -- POS item id ('item|modifier' for a size), or 'mrn|portion' for Webtrition
  linked_product_id  uuid references products,  -- target 'product'
  scope_level        text check (scope_level in ('concept','company','store')),
  scope_id           uuid,
  linked_at          timestamptz not null,
  unlinked_at        timestamptz            -- closed on relink; history kept
);
create unique index on product_links (product_id, priority) where unlinked_at is null;
create unique index on product_links (source_system, external_id, scope_id) where unlinked_at is null;

create table product_source_values (         -- harvested by the ETL, already mapped
  link_id       uuid primary key references product_links,
  values        jsonb not null,             -- WAND attribute names only
  source_hash   text not null,
  harvested_at  timestamptz not null
);

create table menu_places (                   -- a named station, location group or daypart (§6.1, §6.4)
  id          int primary key generated always as identity,
  owner_level text not null check (owner_level in ('concept','company')),  -- concept for retail
  owner_id    uuid not null,
  kind        text not null check (kind in ('station','location_group','meal_period')),
  name        text not null                  -- the name shown; follows a rename (§6.1)
);

create table menu_place_names (              -- every name that means this place
  owner_id    uuid not null,                 -- the place's owner
  kind        text not null,
  name_key    text not null,                 -- normalized: no capitals, punctuation or extra spaces
  place_id    int  not null references menu_places,
  linked_by   text not null,                 -- 'etl', or the user who linked a renamed station
  primary key (owner_id, kind, name_key)
);

create table product_variants (              -- Served at: a product at one station or location group in one daypart (§6.4)
  id              uuid primary key,
  product_id      uuid not null references products on delete cascade,
  station_id      int  references menu_places,  -- matched by name (§6.1), not Webtrition's ID;
                                            -- a location group for retail (§6.4); null = Any section (custom only).
                                            -- A custom item's section uses this column too (D135)
  meal_period_id  int  not null references menu_places,  -- the daypart, matched by name
  source_values   jsonb not null default '{}',  -- last seen menu item values: name, price
  detail          jsonb,                    -- nutrition / allergens only when they differ from the product's
  detail_hash     text,
  offered_days    smallint,                 -- custom only; bit 0 = Sunday, 127 = every day. Webtrition: variant_offered_days
  status          text not null default 'active' check (status in ('active','inactive')),
                                            -- inactive: no longer served, or removed by hand; its values are kept
  first_seen      date, last_seen date,
  unique nulls not distinct (product_id, station_id, meal_period_id)
);

create table product_values (                -- local overrides per level, on the product or one variant
  id          uuid primary key,
  product_id  uuid not null references products,
  variant_id  uuid references product_variants,  -- one station and daypart
  station_id  int  references menu_places,  -- one named station or section, all its dayparts (§15.3)
  any_section boolean not null default false,  -- the same for Any section, which has no station_id
                                            -- None of the three set = the product
  level       text not null check (level in ('concept','company','store')),
  level_id    uuid not null,
  values      jsonb not null,               -- any attribute, incl. translations {"fr-CA": {...}}
  origins     jsonb not null default '{}',  -- translations: source text, and the store one came up from (§7.9)
  updated_by  uuid,
  check (num_nonnulls(variant_id, station_id, nullif(any_section, false)) <= 1)
);
create unique index on product_values (product_id, coalesce(variant_id, '00000000-0000-0000-0000-000000000000'),
  coalesce(station_id, -1), any_section, level, level_id);
```

### 7.3 Location products

```sql
create table location_products (             -- each store's resolved product set; always available
  store_id        uuid references stores,
  product_id      uuid references products,
  values          jsonb not null,           -- fully resolved (§11 F6 step 4, without dated values)
  sources         jsonb not null,           -- which link or level supplied each attribute
  available_days  smallint,                 -- bit 0 = Sunday; seen pattern in the current cycle
  meal_periods    int[], station_ids int[],
  status          text not null default 'active' check (status in ('active','archived')),  -- §10.5
  last_seen       date,                     -- last date the store's source served it (any variant); for display only
  last_used       date,                     -- the last day it was in use here (§10.6); null = never
  archive_on      date,                     -- Archiving soon (§10.5): the day it's archived by itself; null when no clock is running
  delays          smallint not null default 0,  -- how many times someone chose Keep longer
  archived_at     timestamptz,
  customized      boolean not null default false,  -- has edits (§10.5): kept longer once archived
  purge_after     date,                     -- archived_at + 30 days, or + 366 for a customized Webtrition product;
                                            -- null when a store archived an approved product for itself
  archived_by     text,                     -- 'auto' or a user id
  version         bigint not null,
  resolved_at     timestamptz not null,
  primary key (store_id, product_id)
);
create index on location_products (store_id, status);

create table location_product_variants (     -- each store's resolved variants; the product row above + variant differences
  store_id        uuid references stores,
  variant_id      uuid references product_variants,
  product_id      uuid not null,
  values          jsonb not null,           -- only attributes that differ from the store's product values
  available_days  smallint,                 -- seen pattern for this station + daypart in the current cycle
  version         bigint not null,
  primary key (store_id, variant_id)
);
create index on location_product_variants (store_id, product_id);
```

A product card shows the product with its variants (station + daypart) and its other sizes (same
`family_key`). Viewing or editing is done on the product (all variants) or on one variant; the card says
which (§15.6).

### 7.4 Sources, catalogs and mapping

```sql
create table store_sources (
  store_id       uuid references stores,
  source_system  int,
  active         boolean not null default false,
  priority       int not null,              -- link priority at this store; lower it to demote a POS
  create_mode    text not null check (create_mode in ('auto','none')),
                 -- auto: Webtrition, a projection per new item
                 -- none: link only; the concept makes its own items (§7.9)
  refresh        text not null,             -- 'cycle' (Webtrition) | interval, e.g. '5 minutes'
  config         jsonb not null default '{}',  -- credentials reference, ids
  primary key (store_id, source_system)
);

create table source_catalog_items (          -- staging catalog: what a POS sends (full pull)
  store_id       uuid references stores,
  source_system  int,
  external_id    text,                      -- 'item|modifier' for each size of an item with size modifiers
  parent_id      text,                      -- the POS item a size came from (becomes family_key)
  name           text,
  values         jsonb,                     -- mapped attributes
  last_seen      timestamptz, gone_at timestamptz,
  primary key (store_id, source_system, external_id)
);

create table concept_item_maps (             -- POS item → projection, once per concept
  concept_id            uuid references concepts,
  source_system         int,
  external_id           text,
  product_id            uuid not null references products,
  mapped_from_store_id  uuid references stores,
  mapped_by             uuid,
  mapped_at             timestamptz not null,
  primary key (concept_id, source_system, external_id)
);
```

### 7.5 Helpers

```sql
create table catalog_terms (                 -- quick-add chips
  owner_level  text, owner_id uuid,          -- concept (retail) / company
  kind         text check (kind in ('ingredient','allergen','icon')),
  term         text,
  seen_count   int, last_seen date, from_source boolean,
  primary key (owner_id, kind, term)
);

create table product_categories (
  id           uuid primary key,
  owner_level  text, owner_id uuid,
  name         text not null, sort int
);

create table product_category_items (
  category_id  uuid references product_categories,
  product_id   uuid references products,
  sort         int,
  primary key (category_id, product_id)
);
```

### 7.6 Product fields

Taken from what the playground's screens use and what Webtrition sends (D92).

| Belongs to | Fields |
|---|---|
| **Product** (recipe + portion) | WAND ID, MRN, portion, name, label name, description, label description, ingredients, allergens (§7.7), calories, nutrition, dietary icons, price, barcode (GTIN), gram weight, combo parts and options (§7.10), status, which fields have local edits |
| **Variant** ("Served at") | Station, daypart, dates offered per menu; name, price or portion when they differ from the product's |
| **One day** | Date, Webtrition menu item ID, menu, sort order, name and price as sent that day |
| **Store** | Unit and location numbers, allergen list and approval (§7.7) |

- **Label name** is separate from the product name: lists and search use the name, labels show the label name
  when it's set.
- **Label description** is the short one for labels; signs use the full description (§6.4). When it's empty, the design
  decides whether to fit the full one or leave it out.
- A missing price is "no price", not 0.00.
- **Locked on Webtrition products (D96):** allergens, nutrition, calories and ingredients can't be
  edited, because they're safety and nutrition facts. Name, label name, description, label description, price and icons can.
- **Not in Webtrition's menu data:** product photos and translations. There's room for both; neither is built yet (D99).

### 7.7 Allergens

Webtrition sends one allergen text per item. It holds more than the major allergens (gluten, garlic, pork and
others), and a `*` marks one that's **at risk** rather than contained.

- **The source text is stored as sent**, with each entry's at-risk mark. What's shown is worked out from it.
- **What's shown (D93):** only the Big 9 in the US: Eggs, Fish, Milk, Peanuts, Sesame, Shellfish, Soybeans, Tree
  Nuts, Wheat. Canada adds Mustard and Sulphites. Always in alphabetical order.
- **At-risk allergens are included in that list (D94)**, not shown separately. The mark is kept in the data.
- Off by default: a store shows allergens only once that's approved (D100).
- **"Ask Us"** text, sent when an item's allergen data is blocked, is shown in full in place of the list.
- **No allergen text means the item has none (D158),** such as lettuce. A label then lists none, and never claims "allergen
  free". Only an item with no ingredients either is unknown. At the lab store, 472 of 2,306 products have no allergen
  text: 441 list ingredients, and the other 31 look like headings, not food.
- WAND's `mayContain` field is not used. It holds whatever isn't in the Big 9, not a "may contain" list.

```sql
create table store_allergen_rules (
  store_id          uuid primary key,
  allergen_set      text not null check (allergen_set in ('us_9','ca_11')),
  display_approved  boolean not null default false,
  changed_by        text, changed_at timestamptz
);
```

### 7.8 Attributes, templates and mapping

**Every item is a WAND item: a projection (D107).** Importing an item from a source's catalog makes a WAND item with
its own ID, and links it to the source item. From then on, labels, menus and signs read only the WAND item, never
the source's own fields. Sources can be added, swapped or removed underneath it.

Four separate things decide what an item has and where each value comes from:

| | Question it answers | Set by |
|---|---|---|
| **Attribute** | What is this value called, everywhere in WAND? | WAND, in Admin |
| **Source map** | Which source field fills which attribute? | WAND, in Admin |
| **Item template** | Which attributes does this kind of item have? | WAND to start with; a concept edits or adds |
| **Item change** | Which source controls this attribute on this one item? | Company or concept, on the item |

**Attributes (D108).** One standard list. `calories`, `cals` and `Cals.` are all the attribute `calories`.
- The value is stored plain (`930`), with its unit defined by the attribute. How it's written ("930 Cal") is a display
  format in the template, never part of the value.
- Known spellings (`aliases`) only suggest a match while a source is being mapped. The saved map decides. Names
  alone aren't enough: Webtrition sends both `calories` (930, per portion) and `kCalPer100g` (237.02), and both
  look like calories.
- A source can't create an attribute. A field nobody has mapped is listed in Admin as unmapped and shown nowhere.

**Source maps (D109).** One map per source type, because WAND knows each source's structure. Webtrition's is set once
for everyone. A concept, company or store can change single lines where its setup differs, such as a POS that
keeps the menu name in a custom field; the nearest level wins.

**Item templates (D110).** Which attributes an item has, which are required, their order, and their display formats.
- A Webtrition item uses the Webtrition template: MRN, portion, allergens, nutrition and so on. Other items need
  others: WAND's quick-service (QSR) template probably has no portion, for example.
- **There's more than one right way to set this up (D114).** A concept whose items need portion can keep using the QSR
  template and add it, or make a template of its own. Both work fully, and it can move from one to the other
  later. The system doesn't push either.
- **An attribute no design uses does no harm.** It reaches a label, menu or sign only when the visual design uses it. So
  when WAND adds one to a template, it's inherited, and nothing on screen changes until a design includes it.
- Import picks the source's default template; a concept can choose another, and it can be changed on an item.
- **Custom items use the template of the items they sit beside,** because they share the same labels and
  menus. A custom item on a Webtrition label has the Webtrition attributes, filled in by hand.
- **WAND gives the head start, customers can do it themselves (D112).** WAND makes templates for known patterns in
  Admin. Someone with concept-level access can edit one for their concept, or add their own, in Studio, without
  waiting for WAND.
- **An edit belongs to the concept that made it,** as a local change (§6.3): other concepts don't see it, WAND's later
  changes still arrive for the rest, and it can be reverted.
- **Admin shows what customers have done:** every concept's added templates and edits, side by side with WAND's. WAND
  can make a common one a standard template. Doing so changes nothing for the concepts that already have their own.
- **Who counts as a power user:** for now, anyone who can edit at the concept level. There's no separate permission
  yet. It's one check in one place (`can_edit_templates`), so a real permission can replace it later.
- Changing an item's template hides attributes the new one doesn't have. Their values are kept.
- A template says what an item *has*. A target's attribute profile (D51) says what a label or sign *receives*.

**Changing the source on one item (D111).** Normally the source's map applies as it is. In rare cases one item needs
another source for one attribute: a Webtrition item whose price comes from the POS.

| Attribute | Webtrition | POS | Controlled by |
|---|---|---|---|
| Name, description, calories, allergens | mapped | – | Webtrition |
| Price | **cancelled** for this item | **added** for this item | POS |

- The item has two links, and each attribute has exactly one controlling source. Linking a second source changes
  nothing by itself; someone says which attributes it controls.
- **Cancelled means cancelled.** If the POS has no price, the item has no price and is flagged. It never falls back to
  Webtrition's price, because a wrong price is worse than a missing one.
- It covers all the item's variants, and applies at the concept, company or store where it's set, and below.
- A local edit still wins over any source.
- **Allergens, nutrition, calories and ingredients can't be moved** away from Webtrition on a Webtrition item (D96).
- The item shows which source controls each attribute, and the change can be reverted.

```sql
create table attributes (                    -- the standard list
  key        text primary key,               -- calories, price, allergens…
  label      text not null,
  type       text not null check (type in ('text','number','money','boolean','list','image')),
  unit       text,                           -- 'kcal per portion'
  aliases    text[] not null default '{}'    -- calories: cals, cal, kcal; suggestions only
);

create table source_attribute_maps (         -- one map per source type, with changes per level
  id             uuid primary key,
  source_system  int  not null,
  item_type      text not null default 'product' check (item_type in ('product','modifier','discount')),
  attribute      text not null references attributes,
  source_field   text,                       -- path in the source's data; null = not mapped at this level
  transform      text,                       -- optional: text_to_number, cents_to_dollars, code_to_icon…
  level          text not null default 'wand' check (level in ('wand','concept','company','store')),
  level_id       uuid,
  unique nulls not distinct (source_system, item_type, attribute, level, level_id)
);

create table item_templates (
  id           uuid primary key,
  name         text not null,
  owner_level  text not null check (owner_level in ('wand','concept')),
  owner_id     uuid
);

create table item_template_attributes (
  id           uuid primary key,
  template_id  uuid not null references item_templates on delete cascade,
  attribute    text not null references attributes,
  concept_id   uuid,                         -- null = the template itself; set = that concept's change to it
  removed      boolean not null default false,  -- the concept took this attribute out
  required     boolean not null default false,
  sort         int,
  editable_below  boolean not null default true,  -- false = locked below the concept (§7.9)
  format       jsonb,                        -- {"unitLabel":"Cal","unitPosition":"after","decimals":0}
  updated_by   uuid, updated_at timestamptz not null,
  unique nulls not distinct (template_id, attribute, concept_id)
);

create table template_defaults (             -- the template an imported item gets
  source_system  int not null,
  concept_id     uuid,                       -- null = every concept
  template_id    uuid not null references item_templates,
  unique nulls not distinct (source_system, concept_id)
);

create table product_attribute_sources (     -- rare: this item takes this attribute from another source
  product_id     uuid not null references products on delete cascade,
  attribute      text not null references attributes,
  level          text not null check (level in ('concept','company','store')),
  level_id       uuid not null,
  source_system  int  not null,              -- the only source used for it, at this level and below
  source_field   text,                       -- null = the field in that source's own map
  set_by         uuid, set_at timestamptz not null,
  primary key (product_id, attribute, level, level_id)
);
```

### 7.9 Two ways items are made

Both end in the same thing, a projection (§7.8). They differ in who makes it and what may change below (D116).

| | **Imported up** (Webtrition) | **Brand down** (retail) |
|---|---|---|
| Who makes the item | The import, from what each store serves | The concept, by hand |
| What's imported | Nearly everything | Nothing. Catalog items from a lab or other store are only *linked* to it |
| Owned by | The company: one item for all its stores | The concept: one item everywhere |
| Name and description | From Webtrition; company or store can change them | From the concept; the same everywhere |
| Price | From Webtrition, or the store | From each store's own linked catalog item |
| Translations | Made once, shared through the company (below) | Made once, at the concept |

**Imported up: translations are made once (D117).** Many stores of a company serve the same item, and nobody should
translate it twice.

1. A store translates an item, and the company has no translation for it in that language.
2. The translation is also saved **at the company**, marked with the store it came from. Every other store inherits it.
3. The store that made it has it **locally applied**. If the company edits the translation, the other stores get the edit
   and that store keeps its own, until it reverts (§6.3).

- **The company's copy follows its store until the company edits it (D119).** If that store corrects a typo, the correction
  reaches every store that inherits it. Once someone edits it at the company, it's the company's own and no longer
  follows. If the store reverts or removes its translation, the company's copy stays, so other stores don't lose it.
- If the company already has a translation, a store's own is local to that store and goes no further.
- If several stores already have different ones, the oldest becomes the company's and the others stay local.
- It works per attribute and language: a translated name can come from one store and the description from another.
- Only translations move up. A store's own name, price or icon says something about that store, so it stays there.
- The source text is saved with each translation. If the name it translates has since changed, or a store
  shows a different name, the translation is flagged to check.

**Custom products** have no source. The company owns them, whether they're made in Studio or in Operator Hub. One made in
Operator Hub starts at that store only and waits for approval in Studio (§10.6).

**Brand down: the concept keeps control (D118).** There is one version of a brand's item, called the same thing
everywhere, but its price is different at each location.

- The concept makes the item, then links it to the matching catalog item from a lab store or any store. POS ids are the
  same across a concept, so one link normally covers every store; a store whose id differs gets its own link.
- **Linking brings in only what the concept lets it,** set in its source map lines (§7.8). By default that's price and out of stock, read from each store's
  own POS. A name in the POS never changes the brand's name.
- **Attributes are locked below the concept** unless it opens them (`editable_below`). A locked attribute can't be locally
  applied, so there's nothing to revert. This is the one limit on §6.3.
- A catalog item nobody linked stays in the staging catalog and never becomes an item by itself.
- A store with no price for the item shows none, and it's flagged. It never borrows another store's price.

One store can have both kinds, side by side on the same labels and signs.

### 7.10 Combos and options

**An item can have parts, in groups (D149).** That covers both cases:

- **Included:** every part comes with the item. That's a combo: a salad, its protein and its dressing.
- **A choice:** parts someone picks, adds or leaves out. Those are options, which a POS calls modifiers: one egg or two, a
  flavor, add bacon, no tomato.

The parts are items themselves, so names, translations, prices per store, out of stock and links to a source all work the
way they already do. The dressing in a combo is the same product that's sold alone. A part that's never sold alone, such as
"no tomato", is an item of kind `option`: it's never in a pick list and can't be scheduled.

**What Webtrition sends** (lab store, 28 days, 16 combos; a test store, so real ones may differ):

- One price for the whole combo, or none. Never a price per part.
- Calories, nutrition and allergens per part, none for the whole.
- Some combos are really a choice: "choose your style" tacos arrive as separate combos. They come in as combos, and a person can
  make them options of one item.

**Price (D150).** The first of these that has a price wins:

1. A local edit.
2. A price sent for the whole item.
3. The item's **price rule**, if someone gave it one.

| Rule starts from | Then | Example |
|---|---|---|
| The parts, added up | Take off an amount or a percentage | Pretzel $4.50 + drink $2.50 − $1.00 = $6.00 |
| Another item or source price | Add, subtract, multiply or divide | Studio Playground's price calculation, kept |

- **A missing price is never guessed.** If any price the rule needs is missing, the item has no price and is flagged. The same
  goes for a result below zero.
- **Nothing is added up unless someone chose it.** Webtrition's part prices are for selling the part alone: a chips and queso
  combo sells at $4.50, and its parts alone are $12.00 and $2.50. A Webtrition combo with no price has no price.
- The rule is worked out at each store with that store's prices, rounded to the cent once, at the end.
- When a sent price is used instead of the rule, the item says so.

**What an option does to the price and calories (D152)**

| Effect | Price | Calories |
|---|---|---|
| `none` | Unchanged: a flavor at no extra cost | Its own are shown, if it has any |
| `add` | Base + option: bacon + $1.50 | Base + option |
| `subtract` | Base − option | Base − option |
| `replace` | The option's price is the item's price: 2 eggs, $5.50 | The option's are the item's |

- Price and calories each have their own effect. Two eggs can replace the price and add to the calories.
- **An item whose options set its price shows a range,** from the cheapest to the dearest required choice. Optional extras are
  never part of the range.
- **Sizes stay separate items (D65).** A concept can keep a size group as options instead, when a menu should show one item with
  two sizes. It's one or the other for a group, so nothing shows twice.

**Calories, nutrition and allergens of a combo (D153).** They're worked out from its parts and can't be edited (D96).

- Calories and nutrition are the sum. If one part's value is missing, the total is missing too, never a part of the sum.
- Allergens are every part's together, with the at-risk marks kept. A part with none adds none. If one
  part is unknown (§7.7), the combo is unknown. If one part
  says "Ask Us", so does the combo.
- A dietary icon such as vegan shows only when every part has it.
- **An option's allergens and icons stay with the option.** They're sent beside it and never mixed into the item's own.
  Leaving something out never removes an allergen from the item.

**Cues for the design (D154).** Designs are free to use the data as they like. Each group says two things about itself:

| Cue | Values |
|---|---|
| `kind`: what it is | `size`, `flavor`, `style`, `add_on`, `removal`, `other` |
| `show_as`: where it belongs | `description`, `callout` by the item, `list` by the item, `menu` once for the whole menu, `hidden` |

- **Each option is on or off for the menu (D155).** Options from a POS start **off**, including ones that arrive later, so
  "no tomato" stays away until someone turns on what matters, such as Texas size.
- One group can belong to many items, such as one flavor list for every shake. With `show_as` = `menu` it's sent once for the
  menu instead of on each item.
- `show_as` can differ per item. A cue is a hint: a design without room for a list may leave it out.
- **Turning on an option changes a screen only if its attribute profile has `parts` or `options`** (§7.8, D114).

**Scheduling.** A combo is scheduled like any item, and has its own Served at. Its parts are in the pick list only where
they're also served alone. Options are never scheduled; they go wherever their item goes.

**Who sets them.** The item's owner sets groups, cues and price rules: the concept for retail, the company for Webtrition and
custom items. A store has its own option prices and out of stock.

**A store can turn options on and off for its own menus (D157),** because it knows what matters on its board. It's a local
change like any other (§6.3): the store sees that it's locally applied, later changes from above don't undo it, and it can
be reverted. A company can do the same for its stores. The owner can lock a group, and then its options are the same everywhere.
Price rules follow §6.3 too.

**Each POS is different.** A new one needs its fields mapped to groups, options and effects, not new tables. `other` and the
raw group name are kept for what doesn't fit yet.

```sql
create table part_groups (                   -- a combo's parts, or one set of options; can be shared by items
  id             uuid primary key,
  owner_level    text not null check (owner_level in ('concept','company')),
  owner_id       uuid not null,
  name           text not null,              -- 'Flavors'; a combo's own name for its parts
  mode           text not null check (mode in ('included','choice')),
  kind           text check (kind in ('size','flavor','style','add_on','removal','other')),
  min_choices    int  not null default 0,    -- 1 or more = required
  max_choices    int,                        -- null = no limit
  editable_below boolean not null default true,  -- false = lower levels can't turn its options on or off
  source_system  int, external_id text,      -- the source's own modifier group
  check ((mode = 'choice') = (kind is not null))
);
create unique index on part_groups (owner_id, source_system, external_id) where external_id is not null;

create table part_group_items (
  id               uuid primary key,
  group_id         uuid not null references part_groups on delete cascade,
  product_id       uuid not null references products,  -- the part or option, with its own price and calories
  sort             int  not null,
  quantity         numeric not null default 1,         -- three tortillas = 3 when the part is one
  price_effect     text not null default 'none' check (price_effect in ('none','add','subtract','replace')),
  calories_effect  text not null default 'none' check (calories_effect in ('none','add','subtract','replace')),
  shown            boolean not null default false,     -- options: on the menu or not, as the owner set it
  unique (group_id, product_id)
);                                            -- effects and shown are for choices; included parts always count

create table option_shown (                  -- on or off, changed below the owner; no row = inherited
  group_item_id  uuid not null references part_group_items on delete cascade,
  level          text not null check (level in ('company','store')),
  level_id       uuid not null,
  shown          boolean not null,
  updated_by     uuid, updated_at timestamptz not null,
  primary key (group_item_id, level, level_id)
);

create table product_part_groups (
  product_id  uuid not null references products on delete cascade,
  group_id    uuid not null references part_groups,
  sort        int  not null default 0,
  show_as     text not null default 'hidden' check (show_as in ('description','callout','list','menu','hidden')),
  primary key (product_id, group_id)
);

create table product_price_rules (           -- used only when no price is set or sent
  product_id  uuid not null references products on delete cascade,
  level       text not null check (level in ('concept','company','store')),
  level_id    uuid not null,
  starts_from text not null check (starts_from in ('parts','steps')),
  steps       jsonb not null default '[]',   -- in order: {"op":"subtract","amount":1.00}, {"op":"subtract","percent":10},
                                             -- {"op":"add","productId":"…"}
  updated_by  uuid, updated_at timestamptz not null,
  primary key (product_id, level, level_id)
);
```

## 8. Data model: ETL

```sql
create table source_sync_policies (          -- per source system, overridable per store (§5.2)
  source_system   int  not null,
  store_id        uuid,                     -- null = default for the source
  validate_every  interval not null,        -- Webtrition 15 min; PAR 1 day
  validate_days   int,                      -- days per here-and-now pull (Webtrition 1); null = full catalog
  max_age         interval not null,        -- older = stale
  min_interval    interval,                 -- shortest gap the source allows
  daily_quota     int,                      -- pulls per day the source allows
  force_allowed   boolean not null default true,
  window_start    time, window_end time,    -- when here-and-now runs; null = always
  unique nulls not distinct (source_system, store_id)
);

create table source_sync_status (            -- scheduler state per store and source
  store_id        uuid,
  source_system   int,
  last_pull_at    timestamptz,
  last_ok_at      timestamptz,
  pulls_today     int not null default 0,
  next_due_at     timestamptz,
  next_allowed_at timestamptz,              -- from min_interval / quota
  last_error      text,
  primary key (store_id, source_system)
);

create table sync_jobs (                     -- the priority queue
  id             bigserial primary key,
  store_id       uuid not null,
  source_system  int  not null,
  kind           text not null check (kind in ('force','ui_uncached','validate','warm','seed')),
  priority       int  not null,             -- force 0, ui_uncached 1, validate 2, warm 3, seed 4
  date_from      date, date_to date,         -- days to pull (null = full catalog)
  requested_by   text,
  status         text not null default 'queued' check (status in ('queued','running','done','failed','refused')),
  dedupe_key     text,                      -- store|source|dates: single-flight
  created_at     timestamptz not null default now(),
  finished_at    timestamptz
);
create unique index on sync_jobs (dedupe_key) where status in ('queued','running');

create table source_menu_days (              -- day-level validation cache
  store_id       uuid not null,
  source_system  int  not null,
  service_date   date not null,
  fetched_at     timestamptz not null,
  payload_hash   text,
  status         text not null check (status in ('ok','not_published','failed')),
                                            -- not_published: Webtrition has no menu for that date yet
  primary key (store_id, source_system, service_date)
);

create table source_menu_items (             -- one dated Webtrition menu item; kept slim
  store_id            uuid not null,
  source_system       int  not null,
  service_date        date not null,
  menu_item_id        int  not null,        -- unique per date / meal period / station, except a combo's parts
  combo_order         int  not null default 0,  -- a part's place in its combo; 0 for the combo itself and outside one
  combo_name          text,
  combo_key           text,                 -- on the combo's own row, which has no mrn (§7.10)
  menu_collection_id  int,                  -- template it came from (F1b)
  meal_period_id      int, station_id int,  -- WAND places (§6.1), already translated from Webtrition's IDs
  mrn                 text, portion text,  -- with mrn: the product
  variant_id          uuid,                 -- product_variants row for mrn + portion + station + meal period
  source_sort         int,
  name                text, price text,     -- the menu item's own values for that day; a combo's price is on its own row only
  detail_hash         text,                 -- hash of nutrition / allergens / ingredients / icons
  primary key (store_id, source_system, service_date, menu_item_id, combo_order),
  foreign key (store_id, source_system, service_date) references source_menu_days on delete cascade
) partition by range (service_date);
create index on source_menu_items (store_id, service_date, mrn, portion, station_id, meal_period_id);
```

Detail (nutrition, allergens, ingredients, icons) is **not** stored on dated rows. It is stored once per
product in `product_source_values` (§7.2). When a day's `detail_hash` differs from the product's, the
ETL updates the product's harvested detail (F2). A menu item whose detail differs from its product (one station's
version of it) stores that detail on its variant, which is what the hash catches.

```sql
create table source_cycles (                 -- Webtrition menu cycle per store
  store_id             uuid,
  menu_collection_id   int,
  rotation_days        int not null,        -- menu templates `duration` / cyclemenus `menuRotationPeriod`
  start_date           date, end_date date,  -- the template's active range
  next_play_date       date,
  active               boolean not null,    -- from the menu list check (F1b)
  ended_at             date,                -- the day the check found it no longer active
  detected_at          timestamptz not null, -- when WAND first saw it
  seeded_at            timestamptz,          -- null = seed still needed
  primary key (store_id, menu_collection_id)
);

create table source_place_ids (              -- Webtrition's IDs in one menu → WAND places (§6.1)
  store_id            uuid,
  menu_collection_id  int,
  source_id           int  not null,         -- Webtrition's station or meal period ID
  place_id            int  not null,
  primary key (store_id, menu_collection_id, source_id),
  foreign key (store_id, menu_collection_id) references source_cycles on delete cascade
);

create table template_products (             -- which products a store's menu template contains (§10.5)
  store_id            uuid,
  menu_collection_id  int,
  product_id          uuid,
  primary key (store_id, menu_collection_id, product_id),
  foreign key (store_id, menu_collection_id) references source_cycles on delete cascade
);
create index on template_products (store_id, product_id);
```

```sql
create table variant_offered_days (          -- dates a variant is offered, per menu (§5.8)
  store_id            uuid,
  menu_collection_id  int,
  variant_id          uuid,
  service_date        date not null,
  seen_at             timestamptz not null, -- when a source last confirmed it
  primary key (store_id, menu_collection_id, variant_id, service_date),
  foreign key (store_id, menu_collection_id) references source_cycles on delete cascade
);
create index on variant_offered_days (store_id, service_date);

create table etl_sites (                     -- stores someone has switched, on or off (§5.8)
  store_id      uuid primary key,
  source_system int  not null,
  unit_id       text, location_id text,      -- from the store's WAND integration settings
  enabled       boolean not null default false,
  changed_by    text, changed_at timestamptz,
  check (not enabled or (unit_id is not null and location_id is not null))
);

create table etl_site_changes (              -- who switched a site, and when; kept for good (D140)
  id            bigint generated always as identity primary key,
  store_id      uuid not null references etl_sites,
  enabled       boolean not null,
  unit_id       text, location_id text,      -- the numbers it was switched with
  changed_by    text not null, changed_at timestamptz not null default now()
);

create table etl_runs (                      -- every Webtrition request for a site, 30 days (D140)
  id             bigint generated always as identity primary key,
  store_id       uuid not null references etl_sites,
  workflow       text not null,              -- test | products | week | validation
  started_by     text,                       -- the person; null = the ETL's own schedule
  menu_date      date not null,
  result         text not null,              -- running | ok | failed | empty | short
  http_status    int, items_reported int, items_received int, items_rejected int,
  response_bytes int, fetch_ms int, error text,
  started_at     timestamptz not null default now(),
  finished_at    timestamptz                 -- null and older than a few minutes = it didn't finish
);
create index on etl_runs (store_id, started_at desc);
```

`max_enabled_sites` is an ETL setting: 1 during the build stage (D80).

Freshness of a day = `now() - source_menu_days.fetched_at` compared with the policy's `max_age`.

## 9. Data model: scheduling

```sql
create table dayparts (
  id                      uuid primary key,
  store_id                uuid not null,
  name                    text not null, sort int, color text,
  source_meal_period_ids  int[]             -- which meal period places (§6.1) feed it
);

create table daypart_hours (                 -- when each daypart runs, per weekday, store time zone
  daypart_id  uuid references dayparts on delete cascade,
  weekday     smallint check (weekday between 0 and 6),   -- 0 = Sunday
  starts      time not null,
  ends        time not null,                -- ends < starts = runs past midnight; it belongs to the
                                            -- date it starts on (D50)
  primary key (daypart_id, weekday)
);

create table attribute_profiles (            -- which attributes a kind of target receives (D51)
  id          text primary key,             -- 'label_2in', 'label_3in', 'signage', …
  attributes  text[] not null               -- e.g. {name, price, icons}
);

create table menu_targets (
  id           uuid primary key,
  store_id     uuid not null,
  kind         text not null check (kind in ('label','zone')),
  external_id  text not null,               -- AIMS label id / signage zone id
  name         text,
  menu_source  text check (menu_source in ('webtrition','retail')),  -- null = the store's
  location_group_id  uuid references location_groups,  -- the place it stands in (§6.4)
  config       jsonb not null default '{}', -- pages per daypart; zones report capacity + overflow rules
  attribute_profile  text references attribute_profiles,
  delivery     text not null default 'online' check (delivery in ('online','offline')),
                                            -- offline = receives offline packages (§12.5)
  unique (store_id, kind, external_id)
);

create table menu_weeks (                   -- default row + only weeks with their own schedule (§4.7)
  id                uuid primary key,
  target_id         uuid not null references menu_targets,
  kind              text not null check (kind in ('default','week')),
  week_start        date,                   -- null for default
  origin            text not null check (origin in ('default','copy','recurring','manual')),
  origin_week_id    uuid references menu_weeks,
  recurrence_weeks  int,                    -- set on a week that repeats every N weeks
  recurrence_end    date,                   -- optional last week it repeats
  edited            boolean not null default false,  -- true = changed after it was made (Override)
  materialized_at   timestamptz,
  check ((kind = 'default') = (week_start is null))
);
create unique index on menu_weeks (target_id) where kind = 'default';
create unique index on menu_weeks (target_id, week_start) where kind = 'week';

create table menu_autofill_rules (
  id              uuid primary key,
  week_id         uuid not null references menu_weeks on delete cascade,
  daypart_id      uuid not null references dayparts,
  kind            text not null check (kind in ('source','brand','category')),
  station_id      int, meal_period_id int,  -- 'source': places (§6.1) from the Webtrition week; sets the variant
  brand_id        uuid,                     -- 'brand': every station of that brand at the store (§4.10)
  category_id     uuid,                     -- 'category': optional, never required (§6.4)
  max_items       int,                      -- or the zone's reported capacity
  sort            int
);

create table scheduled_items (               -- one per day (§4.8, D66); Every day = seven rows
  id                      uuid primary key,
  week_id                 uuid not null references menu_weeks on delete cascade,
  day_of_week             smallint not null check (day_of_week between 0 and 6),
                                             -- 0 = Sunday; the date is week_start + day (the Core
                                             -- Menu has weekdays only)
  daypart_id              uuid not null references dayparts,
  product_id              uuid not null,     -- always a projection (MRN + portion for Webtrition)
  variant_id              uuid,              -- Webtrition: required; with the date it finds the link. Retail and
                                             -- custom: optional, sets which Served at values show
  variant_choice          text check (variant_choice in ('user','inferred','review')),
                                             -- user: picked; inferred: chosen by logic (§11 F8);
                                             -- review: more than one station fits, needs a look
  follows_meal_period_id  int,               -- §4.9: another daypart than the page's
  state                   text not null default 'auto' check (state in ('auto','on','hidden')),
                                             -- auto: shows when its variant is linked that date;
                                             -- on: shows anyway (flagged when missing);
                                             -- hidden: a suggested item kept off this day (§4.3)
  position                int,               -- only when pinned by hand
  source_sort             int, item_number int,   -- sort standard, frozen at creation
  overrides               jsonb not null default '{}',  -- this day only
  origin_item_id          uuid
);
create index on scheduled_items (week_id, day_of_week, daypart_id);
create unique index on scheduled_items (week_id, day_of_week, daypart_id, variant_id)
  where variant_id is not null;              -- no duplicates on a page per day (D63)
create unique index on scheduled_items (week_id, day_of_week, daypart_id, product_id)
  where variant_id is null;                  -- custom and retail: once per daypart page per day
create index on scheduled_items (product_id);
create index on scheduled_items (variant_id);

create table variant_day_links (             -- a variant matched to one date's menu item (§4.3, D67)
  store_id        uuid not null,
  variant_id      uuid not null,
  service_date    date not null,
  link_state      text not null check (link_state in ('planned','linked','missing')),
  menu_item_id    int,                       -- set when linked
  moved_to_variant_id uuid,                  -- missing, but the MRN appears as this variant (other station, daypart or portion) that day
  source_fetched_at timestamptz,             -- when that date was fetched (freshness)
  matched_at      timestamptz not null,
  primary key (store_id, variant_id, service_date)
) partition by range (service_date);
create index on variant_day_links (store_id, service_date, link_state);

create table menu_order_locks (              -- frozen order once a day has been shown
  target_id     uuid,
  service_date  date,
  daypart_id    uuid,
  order_keys    text[] not null,             -- scheduled item ids in shown order
  locked_at     timestamptz not null,
  primary key (target_id, service_date, daypart_id)
);

create table resolved_menus (                -- what devices read; this week + next
  target_id         uuid,
  service_date      date,
  daypart_id        uuid,
  items             jsonb not null,          -- ordered items, display values, link state, menu_item_id
  availability      jsonb not null,          -- per item: available | not_in_source | closed
  validation        jsonb not null,          -- per item: validated | stale | unvalidated | limited (§5.3)
  validated_at      timestamptz,             -- oldest source fetch used
  product_versions  jsonb not null,          -- location_products.version used
  hash              text not null,
  resolved_at       timestamptz not null,
  primary key (target_id, service_date, daypart_id)
);

create table shown_menus (                   -- what was actually sent, for past days (I14)
  target_id     uuid not null,
  service_date  date not null,
  daypart_id    uuid not null,
  version       int  not null,               -- 1 = first send that day; +1 per change sent
  items         jsonb not null,              -- compact: product id, display name, price, position,
                                             -- link state; no nutrition
  hash          text not null,
  sent_at       timestamptz not null,
  primary key (target_id, service_date, daypart_id, version)
) partition by range (service_date);

create table menu_change_feed (              -- every change to a resolved menu (§5.5)
  seq           bigserial primary key,
  target_id     uuid not null,
  service_date  date not null,
  daypart_id    uuid not null,
  hash          text not null,
  reason        text,                        -- source_changed | product_changed | schedule_edit | lock
  created_at    timestamptz not null default now()
);
create index on menu_change_feed (target_id, seq);

create table endpoint_subscriptions (        -- webhooks
  id           uuid primary key,
  store_id     uuid not null,
  target_id    uuid,                         -- null = every target in the store
  url          text not null,
  secret_ref   text,                         -- signing secret reference
  push_window  text not null default 'today',  -- today | today_tomorrow | this_week (AIMS: D52)
  last_seq     bigint,                       -- last change delivered
  active       boolean not null default true
);
```

```sql
create table offline_packages (              -- weekly pattern + exceptions for offline devices (§12.5)
  target_id     uuid not null,
  version       text not null,               -- hash of the package contents
  horizon_days  int  not null,               -- how far ahead exceptions are included
  payload       jsonb not null,
  built_at      timestamptz not null,
  current       boolean not null,
  primary key (target_id, version)
);
create unique index on offline_packages (target_id) where current;

create table device_status (                 -- what each device last reported (§13, F15)
  device_id        uuid primary key,         -- devices table, §13
  target_id        uuid,
  package_version  text,                     -- offline devices
  menu_hash        text,                     -- online devices
  last_seen        timestamptz,
  reported_at      timestamptz
);

create table package_deliveries (            -- which package version a device had, when (audit)
  device_id    uuid not null,
  target_id    uuid not null,
  version      text not null,
  active_from  timestamptz not null,         -- reported by the device on reconnect
  active_to    timestamptz,
  primary key (device_id, active_from)
);
```

Retention: `menu_change_feed` keeps 7 days; `offline_packages` keeps the current and previous version
for 30 days; `package_deliveries` keeps 8 weeks, like `shown_menus`.

## 10. Data retention, volume and scale

### 10.1 What is kept, and for how long

| Data | Table | Kept | Why |
|---|---|---|---|
| Dated Webtrition menu items | `source_menu_items`, `source_menu_days` | Today through next week, plus days fetched for future weeks until they're past `max_age` | Validation and planning only; Webtrition is the system of record |
| POS staging catalog | `source_catalog_items` | Current catalog; gone items 30 days after `gone_at` | Mapping work and change detection |
| Products (projections) | `products`, `product_links`, `product_source_values`, `product_values`, `location_products` | Per store: archived 7 days after no active or upcoming menu template contains it, unless in use; purged 30 days after archiving, or 366 days if it has edits (§10.5); retired by hand. Products made in WAND: §10.6 | Identity across dates and APIs, without unbounded growth |
| Store product sets | `location_products` | Always current; rebuilt on change | Enrichment and fallback |
| Menu cycles | `source_cycles`, `template_products` | Current and next template; ended ones 1 year | Seeding, template detection, and deciding what is on the menu |
| Offered dates | `variant_offered_days` | One rotation of each active or upcoming menu; removed when the menu ends | Expected days (§5.8) |
| Site list | `etl_sites`, `etl_site_changes` | Always | Which stores the ETL works for, and who switched them |
| Request history | `etl_runs` | 30 days | Seeing what was asked for and why it failed |
| Schedules | `menu_weeks`, `menu_autofill_rules`, `scheduled_items` | Core Menu always; weeks from 8 weeks back to the furthest future week created | History and planning |
| Variant day links | `variant_day_links` | 8 weeks back, like schedules | What each scheduled variant matched, per date |
| Resolved menus | `resolved_menus` | Today through next week | What endpoints read |
| What was shown | `shown_menus` | 8 weeks, like schedules | Past days are read from it; audit |
| Offline packages | `offline_packages` | Current + previous version, 30 days | What offline devices load |
| Device reports | `device_status`, `package_deliveries` | Status current; deliveries 8 weeks | What an offline device actually had |
| Order locks | `menu_order_locks` | Today only | Frozen order |
| Change feed | `menu_change_feed` | 7 days | Endpoint polling and webhook retries |
| Sync jobs and status | `sync_jobs`, `source_sync_status` | Jobs 7 days; status current | Troubleshooting |

Nothing else from a source is kept. Dated Webtrition data older than the cache window exists only as
links (which menu item a variant matched on a date) and in what endpoints were sent.

### 10.2 Volume per store (estimate)

Assumptions, to be checked in phase 2: a large Webtrition store with about 650 menu items a day (630–690
measured), about 1,500 products (MRN + portion) per cycle with about 2,500 variants (station + daypart), 50 targets, 4 dayparts with about 15 items a
page, and 10 weeks of schedules (8 back, this week, next week).

| Table | Rows | Size (with indexes) |
|---|---|---|
| `source_menu_items` (14 days, slim) | ~9,000 | ~3 MB |
| `product_source_values` + `location_products` | ~3,000 | ~10 MB |
| `scheduled_items` (one per item per day: Core Menu once, ~21,000; plus only weeks with their own schedule) | ~21,000–100,000 | ~7–35 MB |
| `variant_day_links` (variants scheduled at the store × dates, shared across targets) | up to ~100,000 | ~12 MB |
| `resolved_menus` (50 × 14 days × 4 dayparts) | ~2,800 | ~12 MB |
| `shown_menus` (50 × 56 days × 4 dayparts × ~1.5 versions, ~1 KB) | ~17,000 | ~20 MB |
| Change feed, jobs, locks, catalog | small | ~2 MB |
| **Total** | | **~70–100 MB per large store** |

Rough scale: 1,000 such stores is about 70–100 GB, most of it scheduled items, shown menus and resolved menus. Copying detail onto
every dated row instead (§8, I13) would add about 25 MB per store for the cache alone.

### 10.3 How retention runs

- Date-keyed tables (`source_menu_items`, `variant_day_links`, `resolved_menus`, `shown_menus`, `menu_change_feed`) are
  partitioned by date (weekly). Retention drops whole partitions instead of deleting rows.
- A daily job (F11) drops expired partitions, deletes past-window `source_menu_days`, deletes
  `menu_weeks` older than 8 weeks (their scheduled items cascade; links drop with their date
  partitions), and ages out catalog rows and terms.
- Products are archived and purged per §10.5 and §10.6. Nothing else in retention deletes products.

### 10.4 Scale as an enterprise service

Sizing example (assumptions, to confirm): 5,000 stores, 50 targets each (250,000 targets), most stores
on Webtrition.

| Load | Estimate | How the design handles it |
|---|---|---|
| **Webtrition validation** | 5,000 stores × 96 one-day pulls = ~480,000 calls a day; ~6/s on average, several times that at morning peaks. Each call takes 3–6 s, so ~100+ in flight at peak. | Validate only stores with active targets, only inside their window; one-day pulls; single-flight. **Biggest external dependency:** confirm WAND wds / Compass capacity, and consider calling Compass directly where it's faster (3.3 s vs 4–6 s measured). Lengthen `validate_every` outside meal periods if needed. |
| **Device reads** | 250,000 targets polling every minute = ~4,000 requests/s, nearly all `304` | Reads hit precomputed `resolved_menus` by hash (cacheable in Redis or at the edge); push (webhooks / AIMS) preferred so most devices don't poll |
| **Fan-out from one edit** | A company edit (a translation) over 300 stores re-resolves up to 300 × 50 targets × 14 days × 4 dayparts ≈ 840,000 menus; a concept edit can reach millions | Only menus containing that product (index product → scheduled items); queued in batches, **today first**, then this week, then next; idempotent and coalesced (several edits to one product = one rebuild) |
| **Storage** | ~70–100 MB for a large store, much less for most; worst case ~500 GB for 5,000 large stores | Bounded by retention; Core Menu by reference keeps schedules small; date partitions; shard by company (for example Citus) beyond a few TB |
| **AIMS push** | Daypart changes across thousands of stores at the same minute | Push only changed hashes; spread through the push queue; respect AIMS rate limits |

What makes it work at that scale:
- **The request path only reads precomputed data.** Devices and the API never wait on a source for today
  through next week.
- **Source calls are policy-driven and bounded**, per store and source, not per request.
- **Storage is bounded** by retention, slim dated rows and Core Menu by reference.
- **Stateless services and horizontal workers.** Any worker can take any job; jobs carry idempotency keys.
- **Per-tenant fairness.** The queue round-robins across companies so one large tenant's fan-out can't
  starve another's validation.
- **Tenant isolation.** RLS by company and store on every table; credentials per source per store.
- **Service levels to measure:** validation lag per store (target: under `max_age`), push latency from a
  source change to the device, share of items `stale` / `unvalidated`, queue depth by priority.

### 10.5 Products no longer on the menu: archive and purge

Products a store's source stops serving (an expired menu template) build up. They're moved out of the
way in steps, **per store** (the same product can be off the menu at one store and on it at another).
The state lives on `location_products.status`.

**On the menu is decided by the store's menu templates, not by a timer.** The menu list
check (F1b, direct from Compass) says which templates are active or about to
start at the store. `template_products` says which products each template contains (written by the
seed and by validation from each item's `menuCollectionId`). A Webtrition product is on the menu while
any active or upcoming template at the store contains it.

| State | When | Effect |
|---|---|---|
| `active` | An active or upcoming menu template at the store contains it, or it's in use | Normal |
| `active` with `archive_on` set (**Archiving soon**) | For **7 days** from the day the templates check finds no active or upcoming template containing it, or from the day it's no longer in use after that | Still listed and can be used, marked "Archiving soon" with the day, and "Not updated since {date}" |
| `archived` (**Archived**) | On `archive_on`, when nobody used it or kept it longer. Also by hand (**Archive now**) | Soft delete: out of lists, quick add, counts and the UI's product rows; found only in the Archived view and as "N archived match" in search. Nothing is deleted: links and `product_values` (all levels, product and variants) stay |
| purged | **30 days** after `archived_at`; **366 days** (a year and a day) if it has edits (`customized`) | Deleted for good (below) |

**The same clock runs for custom products waiting for approval (D167):** 7 days of Archiving soon, archived, then deleted 30
days later. Only what starts and stops it differs (§10.6). The one exception is a Webtrition product with edits, kept 366 days.

- **Edits keep it longer.** A product counts as `customized` when it has any override that applies at
  the store: a `product_values` row at the store, its company or its concept, on the product or any
  variant (names, prices, translations, icons). Those are work someone would lose, so an archived
  customized product is kept 366 days and can be recalled when a later template brings it back (an
  annual or seasonal menu). Without edits there's nothing to lose: the ETL re-creates it from the source
  if it ever returns. `purge_after` is set when it's archived and reset if it gains or loses edits.

- **Comes back on its own.** When a new template contains an `archived` product, or the
  ETL sees it again (`upsert-from-source` finds it by `company, mrn, portion`), the store's row goes
  back to `active` with
  every past edit in place. After a purge it's a new projection: new WAND id, no past edits.
- **Never archived while in use** (§10.6): on a retail label, a sign, the Core Menu, today or a future day
  keeps it `active`, with no clock (the UI shows it as needing attention instead, since its template has ended).
  **Never purged while referenced or on the menu:** an active or upcoming template, a kept week, a variant day link or a `shown_menus` row inside its
  retention postpones the purge. The job skips and logs any it finds.
- **What stops the 7 days:** using it, or a new template that contains it. **Keep longer** starts them again, as often as someone
  chooses it (D164). There's no approval to ask for. Restoring an archived one starts them too.
- **Its details stop updating when its menu ends:** allergens, nutrition and price. It says "Not updated since {date}" wherever
  it's edited or picked, for as long as it's kept.
- **Products made in WAND** (custom and retail) have no menu that ends. §10.6 has their rules.
- **Purge, per store:** the store's `location_products` and `location_product_variants` rows and its
  store-level `product_values`. **Company-wide:** when no store has the product any more and no concept
  or company scheduled item references it, the `products` row, its variants, links, harvested values and
  remaining `product_values`.
- `products.status = 'archived'` when every store that has the product has archived it; `retired` stays
  a by-hand state.
- A product dropped from a menu that is still running stays active until that menu ends (§5.8, D88).
- The day counts here and in §10.6 are platform constants for now, not a setting (Proposed — confirm, P12, P14).
- If the templates check can't run (source down), nothing changes state: products are only archived
  after a successful check.
- Why: without it a store's product set only grows with every menu template, and so does every list,
  search and UI payload built on it.

### 10.6 Products made in WAND: approval, use and archiving

A store can make a custom product and use it at once. Studio reviews it afterwards, so nobody waits at the counter, and
products nobody wants don't pile up (D159).

**Approval and archiving are separate.** `products.review` says what Studio decided. `location_products.status` says whether a
store still has it.

| Product | Archived by itself | Deleted after archiving |
|---|---|---|
| Custom from Operator Hub, **waiting** | After **7 days** not in use | 30 days |
| Custom, **declined** | As soon as it's not in use | 30 days |
| Custom, **approved** or made in Studio | Never. By hand only | 30 days, once Studio archives it |
| Retail (made at the concept) | Never. By hand only | 30 days, once it's archived there |
| Webtrition | **7 days** after its last menu ends, when not in use (§10.5) | 30 days, or 366 with edits |

**In use (D160)** means on a retail label, on a sign, in the Core Menu, or scheduled today or later. A past week doesn't
count. A product in use is never archived by itself.

**The 7 days (D161, D167)** are the same clock as in §10.5 (`archive_on`), and the product says **Archiving soon** the whole time.

| | Custom, waiting | Webtrition |
|---|---|---|
| Starts | It's made, or removed from its last label, sign or schedule | Its last menu ends, or it's removed from its last label, sign or schedule after that |
| Stops | It's used, or Studio approves it | It's used, or a new menu contains it |
| Starts again | The request is resent, or **Keep longer** | **Keep longer** |

Studio sees how many times a product was requested and kept.

**What Studio can do with a waiting product**

- **Approve (D162),** with any edits first. The person picks where it goes: the store that made it, chosen stores, or all of
  the company's stores (`all_stores`). The stores can be changed later, so this is also how a store's idea is shared.
- **Decline,** with a reason the store sees. It stays where it's already in use, can't be added anywhere else, and is archived
  once it's removed. The store can change it and resend the request.
- **Use an existing product instead (D165).** For a duplicate: the existing product takes its place on that store's labels, signs and
  schedules, and the duplicate is archived. The person first sees where the two differ (price, allergens, name). The store's
  price is kept as its own unless they choose otherwise.
- **Archive now (D163),** even while it's in use. The person first sees every label, sign and day that would lose it, at which
  stores, and picks **now** or **after today** (the default). It's removed from those places, and the stores are told who did it
  and why. This works for any product made in WAND, not only waiting ones.

**Names.** Two stores can each have their own "Soup of the day". One store can't have two custom products with the same name.
Offering a product at more stores is refused where that name is taken, and offers the existing product instead.

**Reviewed in order of risk.** Waiting products that are already in use come first, because their allergens were typed by hand and
people can see them. Then those closest to being archived.

**Coming back.**
- A store can restore a waiting product: it waits again, with 7 new days.
- Restoring one that Studio declined or archived sends a new request, and it can't be used until Studio approves it.
- A store can archive an approved product for itself. That hides it there, with no delete date, and it can restore it at any time.

**Last used (D164).** Every product keeps the last day it was in use at each store, Webtrition products included. Studio shows the
latest across stores and how many stores use it now, and can filter to **Never used** or **Not used in 90 days** to clean up. Waiting
products are in that list too. It isn't "last seen", which is when Webtrition last served the item.

**How it runs.** Once a day, in the store's own time zone, after that day's menu check. The check for use and the archiving
are one step, so a product added to a label at that moment is kept. Deleting follows §10.5: anything a kept week or a
`shown_menus` row still refers to waits until those are gone (up to 8 weeks), and its delete date says so.

## 11. Logic flows

### F1 · Seed a store (Webtrition)

Runs when a site is switched on (§5.8), and again whenever a new menu template becomes active (F1b). Not on a schedule.

1. Read menu templates / `cyclemenus` for the active template's cycle length (usually 28 days), range
   and next play date. Save to `source_cycles`.
2. Pull that many days, **one day per call**, two or three at a time (§5.8), with allergen menus included.
3. For each distinct MRN + portion, call `upsert-from-source`: find or create the **company**
   projection (`family_key` = MRN), link it at the store's priority, save the mapped values. For each
   distinct MRN + portion + station + meal period, find or create its **variant** and save the menu item's
   name and price.
4. Record the dates each variant is offered (`variant_offered_days`), its usual weekdays, and the template's products in `template_products`. Set those
   products `active` at the store (§10.5). Rebuild `location_products`.
5. Keep this week and next as the validation cache. Set `seeded_at`.

### F1b · Detect a new menu template

1. **During validation (F2):** a pulled day contains a `menuCollectionId` not in `source_cycles` →
   record it and queue a `seed` job.
2. **Menu list check:** read the store's menu templates direct from Compass (`menu_templates`), with every
   validation run, when a week is opened and on Refresh now (§5.8). A template that is newly active, or about to start (`start_date` / `next_play_date`
   within the next week) → record it and queue a `seed` job so its items exist before it plays.
   A template no longer listed as active → set `active = false`, `ended_at` = today.
3. The seed (F1) runs for that template only.
4. **On the menu (§10.5):** after a successful check, products in no active or upcoming template at
   the store start their 7 days (`archive_on`, §10.5), unless in use. The daily job archives them, with `purge_after` set by `customized`;
   archived products a template contains go back to `active`.

### F2 · Validate here and now (ongoing, per policy)

1. The policy scheduler finds stores where `next_due_at` has passed, inside the window, and queues a
   `validate` job (Webtrition: today only, `validate_days = 1`; near close, tomorrow too).
2. The worker checks the rate limiter (`next_allowed_at`, `daily_quota`). If not allowed, it waits; the
   data stays as is and turns `stale` once past `max_age`.
3. Pull the day(s), one day per call, direct from Compass (§5.8), with allergen menus included. An empty day is
   checked a second time before it counts. Single-flight: a job already queued for
   the same store and days is reused.
4. Compare the payload hash with `source_menu_days`:
   - **same:** update `fetched_at` only (now `validated`);
   - **different:** replace the day's items, upsert any new MRN + portion as a projection and any new station +
     daypart as a variant, update the variant's values (name, price) and the product's harvested detail when `detail_hash` differs (this is how projections stay current after
     the seed), rebuild `location_products`, emit `menu.source_changed {store, dates}`. An unknown
     `menuCollectionId` triggers F1b.
   - either way, re-match the variants scheduled on those dates and write their `variant_day_links`
     (once per variant and date, §4.4).
5. On failure: keep the old day, record `last_error`, retry on the policy (with backoff). Endpoints keep
   showing the last data, marked `stale`.
6. Set `next_due_at = now + validate_every`.

### F2b · Planning, uncached and forced requests

- **Planning (this week, next week):** read `source_menu_days`. Days past `max_age` are returned at
  once and `warm` jobs (one per day) are queued. This week and next are pre-built overnight for sites that
  are switched on (D75), so opening a week validates it instead of loading it.
- **Future week not cached:** show `expected` items at once (§5.8), queue a `ui_uncached` job per day and
  replace each day as it arrives. Callers that need a finished answer wait up to a timeout (~5 s). On time: resolve as `validated`. On timeout or failure: resolve from `location_products`
  as `unvalidated` and update when the job finishes. Those days are dropped once older than `max_age`
  unless they fall in this week or next.
- **Force fresh:** check the menu list (F1b), then queue a `force` job. If the policy allows it (`force_allowed`, quota, min interval),
  it runs first and the caller waits for it. If not, the job is `refused` and the caller gets `limited`
  with `last_ok_at` and `next_allowed_at`.
- A projection is archived 7 days after no active or upcoming menu template at the store contains it
  (F1b), never while in use (§10.5).

### F3 · Pull a POS (ongoing)

1. Pull the full catalog when its sync policy says (`validate_every`, `daily_quota`; e.g. PAR once a
   day). Forced pulls follow F2b's rules.
2. **Expand sizes:** an item with size modifiers (small, medium, large, or similar) becomes one catalog
   entry per size (`external_id = item|modifier`, `parent_id = item`), each with its own price and
   attributes (D65). The attribute map says which modifier groups are sizes. Every other modifier group of a linked
   item becomes an option group, with its options not shown until someone turns them on (§7.10).
3. Diff against `source_catalog_items`: new, changed, gone.
4. **New:** if `concept_item_maps` has it, link the store's projection right away. Otherwise it stays
   in the **staging catalog**. A POS pull never creates a projection (§7.9).
5. **Changed:** update `product_source_values` for linked items (price, out_of_stock…).
6. **Gone:** set `gone_at`. The projection and its link stay. Retail projections never go off the
   menu or get archived because a POS dropped them; only by hand (§10.6).
7. Rebuild affected `location_products` and emit `product.changed`. A projection linked to a
   size gets `family_key` = the parent item id.

### F4 · Set up a concept and add a POS (retail)

1. **Make the items:** the concept creates its projections by hand. It can start one from a catalog item, which fills in
   the form to edit and save; nothing is imported in bulk (§7.9).
2. **Add a POS:** add it to the lab store (or a location) with `create_mode = 'none'`. Pull the
   catalog.
3. A brand manager maps catalog items to existing projections in `concept_item_maps` (name matches
   suggested, a person confirms). POS ids are global across the concept, so one map covers every store.
4. If the concept allows it, a location can **make a brand edit** or **make a brand item** from an
   unmapped catalog item. It's saved at the concept.
5. The ETL links every store of the concept that has that POS.
6. Each location makes the POS active and sets its priority (or lowers the old POS). Projections don't
   change.

### F5 · Open a week (UI view or API request)

1. Find the `menu_weeks` row for (target, week).
2. If missing: if a recurring week lands on it, copy that week's rules and scheduled items into a new row
   (new ids, `origin_item_id`, `origin = 'recurring'`, `edited = false`). Otherwise **create nothing**:
   the week follows the Core Menu by reference (§4.7). No links are copied either way.
3. **Webtrition target:** get the **validation response** for the week's dates from the ETL
   (`GET /source-menu`, `mode = cached` for planning or `fresh` when forced; uncached dates are pulled on
   demand, §5.1). This is the list of what can be scheduled, per date and meal period. Enrich it with
   product values from the product database (one bulk lookup by variant). Dates Webtrition hasn't
   published get **no pick list**: they're marked "not published yet" and items can be added from product
   search only, with links `planned` (D59). Dates not fetched yet show their
   `expected` items inside the menu's active range (§5.8); otherwise they fall back the same way, marked
   `unvalidated`.
4. **Retail target:** no source call. Category rules and the item list read the product database.
5. Match the variants scheduled on each date and write `variant_day_links` (§4.4); a variant already
   matched for that date and fetch is reused.
6. Resolve each day and daypart (F6). Write `resolved_menus` for days in this week and next.

### F6 · Resolve one target, day and daypart

1. **Candidates:** that day's scheduled items for the daypart (§4.7 picks the week); for retail, category
   products too. Brand and station rules only suggest, so they add nothing here (§4.10). On a sign, items
   matched by its menu's position rules are added (§6.4). Match category
   products to scheduled items by product. Drop scheduled items with `state = 'hidden'`.
2. **Day check:** only that day's scheduled items are read. An `auto` item shows if its variant's link
   for the date is `linked` (it follows the source); an `on` item shows anyway, flagged when `missing`.
   Closed days (store `openDays`) show nothing and aren't flagged.
3. **Link and validate** (Webtrition): read the `variant_day_links` row for the item's variant and the
   date (written in F5 / F2). A link needs the same MRN, portion, station and daypart. The same menu
   item listed twice on one day is one item.
   Freshness comes from the day's `fetched_at` and the policy (§5.3).
4. **Values** per attribute, first that has one wins:
   1. the scheduled item's `overrides` (this day);
   2. local overrides: store → company → concept (`product_values`); at each level the variant's
      beats its station's or section's (`station_id`, `any_section`), which beats the product's. The variant is the
      scheduled item's. For custom items without one, it's the item's variant at the target's section and daypart,
      else at Any section (§15.3).
      For retail, it's the one at the target's location group and daypart, or "All day";
   3. if the item names a source for this attribute (`product_attribute_sources`, nearest level), that source's value
      or nothing; steps 4 and 5 are skipped for it (§7.8);
   4. the variant's source values (the day's menu item, or last seen: name, price);
   5. linked sources in priority order: the lowest-numbered link whose attribute map includes the attribute,
      skipping sources not active at the store. This fills gaps: Webtrition doesn't map out_of_stock, so
      a POS linked at priority 2 supplies it;
   6. for the price, the item's price rule, if it has one (§7.10). Calories, nutrition and allergens of a combo
      come from its parts;
   7. otherwise empty.
5. **Order:** if the day has a lock (F10), follow it. Otherwise pinned `position`, then source
   `sortOrder`, then Webtrition menu item id (category fill: category order, then name). Items with no
   source sort after source items.
6. Hash the result. If it changed, write `resolved_menus` and a `menu_change_feed` row (F12).

### F7 · Edit the Core Menu or a week

- **Edit the Core Menu:** processes immediately. Every week that follows it (no row of its own)
  changes at once, because it reads the Core Menu by reference; nothing is re-copied. Cached menus
  from **today** through next week are re-resolved and pushed in the same request. Today's
  lock still applies (removed items drop off, new ones go to the end). Past days never change.
- **Edit a week that only follows the Core Menu:** create its week row, copy the Core Menu's
  rules and scheduled items into it (new ids), set `edited = true` (shown as Override) and apply the edit.
  From then on it no longer follows Core Menu changes.
- **Edit a recurring week (the original):** unedited occurrences (`edited = false`) are re-copied from
  it, from today onward. Editing an occurrence sets its `edited = true`.
- **Copy / paste / recur:** new week rows and items with new ids. Rules, days, states and overrides
  are carried over.
- **Every day edits** write each day's scheduled item (§4.8): adding creates seven, reordering writes
  the same order to each day, an override is written to each. A day changed on its own afterwards keeps
  its own value (shown as Mixed).

### F8 · Add an item

- **One scheduled item per day (D66, §4.8).** Adding on a day creates that day's item only; adding in
  Every day creates seven (`auto`). Adding the same item on another day adds that day.
- **Every Webtrition scheduled item needs a variant (station + daypart).** Logic chooses it whenever it can,
  so people rarely have to:
  1. Adding on a daypart page: the page's daypart is preselected. If the product has one station in that
     daypart, the variant is chosen (`variant_choice = 'inferred'`). Several stations: the person picks
     (`user`). It can always be changed.
  2. Adding an item from another daypart: it follows that daypart (§4.9, `follows_meal_period_id`) and its
     variant comes from that daypart's stations, chosen as in rule 1: one station is chosen
     (`inferred`), several are picked. A single serving location is never asked (D71).
  3. Chosen from a suggestion (§4.10): the rule's station is known, and if that station serves one daypart the variant is known
     (`inferred`). If several rules on the label suggest the same product, the person
     picks the station with it.
  4. Portion: each portion is its own product, so picking the item picks the portion. If that portion is
     served at only one station in the daypart, its variant is chosen with it (`inferred`).
  5. No duplicates: the same variant (or the same custom or retail product) can be on a daypart page
     only once per day; adding it again on that day is refused and the existing item is shown. Two portions of one recipe
     are different products and can both be placed.
- **Webtrition, from the day's list:** pick from the validation response for that date and daypart.
  Each list row is a variant, so the choice is already made. Its link for that date is `linked` at once.
- **Webtrition, from product search:** anything not on that day's response. Stored the same way; its
  link is `missing` and shown as "Not on the source menu Tue". The variant is chosen as above. On a date Webtrition hasn't published,
  search is the only way to add items; the link is `planned` and each result shows the product's usual
  weekdays and meal periods as a hint, never as a menu.
- **Retail:** always a projection from the product database. POS items are mapped to projections, never
  placed directly.
- **Custom quick add:** name check (no second custom product with that `name_key` at the store, §10.6), chips from
  `catalog_terms`, creates a company projection with no source. Made in Operator Hub, it's at that store only, usable at once, and
  `waiting` for approval in Studio.
- Once a day has been shown, a new item goes to the end (F10).

### F9 · A product changes

1. The product database saves an override at the editor's level, on the product or one variant, and
   leaves values applied below it alone (§6.3), unless the person chose Replace local values. A product
   edit also applies to every variant that doesn't override that attribute. Or the ETL harvests a new source value.
2. Rebuild `location_products` for the affected stores. Emit
   `product.changed {product_id, store_ids, attributes, level}`.
3. Scheduling: this-day overrides on scheduled items are kept too; Replace local values clears them from this week
   onward. Re-resolve affected days (F6) and push changed hashes.

### F9b · Update one projection on demand

A person (or an admin tool) asks to refresh a projection, for example to see a recipe change that
menu item validation won't show. The product database asks the ETL to harvest that product's links now
(Webtrition: the recipe for its MRN, `GET /client/{bu}/recipe/{mrn}`; POS: the item, within the
policy's limits). Changed values flow through F9.

### F10 · Frozen order

1. The first time a day / daypart is sent to a target, write `menu_order_locks` with the shown order.
2. After that, an item that shows up later (category fill, added by a person) goes to the
   **end**.
3. It may take a showing position only if it's the only item that could show there.
4. Reordering by hand writes a new lock.

### F11 · Nightly, rollover, retention

- **Daily:** menu list check for every site that is switched on (F1b), then pre-build any missing day of
  this week and next (§5.8). No nightly re-seed.
- **Saturday night rollover:** next week becomes this week; load the new next week.
- **Retention:** as listed in §10: drop expired date partitions, delete past-window cache days, delete
  weeks older than 8 weeks (scheduled items cascade; links drop with their date partitions). Products are archived and purged per §10.5 and §10.6;
  retired by hand.

### F12 · Deliver changes to endpoints

1. `menu.source_changed` or `product.changed` → scheduling re-resolves the affected targets for today
   first, then the rest of this week and next (F6).
2. Each new hash writes `menu_change_feed`.
3. The dispatcher sends rows inside each subscription's `push_window` to its webhook (signed, retries
   with backoff), and advances `last_seq`. The AIMS push is a subscriber.
3b. Each version actually sent for a day writes a `shown_menus` row (the first send also writes the
   order lock, F10).
4. Polling endpoints call `GET /menus` with `If-None-Match` (304 when unchanged) or `GET /changes?since`.

### F13 · Read a menu for any date (UI or API)

1. **Past date:** return the last `shown_menus` version for that target, date and daypart (with earlier
   versions on request). Never re-resolved.
2. **Today through next week:** return `resolved_menus` with its ETag. If its source days are past
   `max_age`, queue a refresh (F2b) and return the cache with freshness states.
3. **Further out:** find the scheduled items for that date (§4.7; a recurring week is copied on first
   access, the Core Menu is read by reference), get the validation response on demand, write links,
   resolve the day (F6) and return it. Not stored as a resolved menu; links are kept. Hold the result
   in the memory cache until its data passes `max_age`.
4. **Forced:** `POST /refresh` first (subject to policy), then as above.
5. **A range of dates** (`from`/`to`): each date is answered on its own by the rules above (its own
   week, its own schedule source, its own links), so a range can cross from a Core Menu week into a
   scheduled week; the response is assembled per day (§12.4).

### F14 · Build an offline package

1. Triggered when anything a package depends on changes for an offline target (`delivery = 'offline'`):
   the Core Menu, a week row or recurring week inside the horizon, a product value, daypart hours.
2. Build the **pattern** from the Core Menu: per daypart, its hours per weekday and its items in
   order, grouped by variant (or product), each with the weekdays it has a scheduled item on and its
   resolved values, trimmed to
   the target's attribute profile.
3. Add **exceptions**: each date inside the horizon (default 8 weeks, **Proposed — confirm**) whose
   scheduled items don't come from the Core Menu (a week's own schedule, a recurring week) or that has a
   Webtrition scheduled item set to `auto` (sent as finished days, since it can't be predicted).
4. Hash the payload as `version`. If it differs from the current one, store it as current, write a
   change feed row and notify subscribers.

### F15 · Device reports in

1. An online device sends its menu hash with each read (`If-None-Match`); an offline device sends its
   package version on reconnect (`POST /devices/{id}/heartbeat`).
2. Update `device_status`. For offline devices, close the previous `package_deliveries` row and open one
   for the reported version, so the record says which version was active and when.
3. A device not heard from in 24 hours is reported (§14), not treated as an error by the menu system.

## 12. APIs

### 12.1 Product database: service request API

| Request | Caller | Does |
|---|---|---|
| `GET /stores/{id}/products?q&day&mealPeriod&category` | Scheduling, UI | Search `location_products`; unavailable items listed as prominently as available ones |
| `GET /stores/{id}/products/{productId}` | Scheduling, devices | One resolved product |
| `POST /products/upsert-from-source` | ETL | Find or create the projection (MRN + portion for Webtrition, size for POS) and variant for a source item; link it; save harvested values |
| `POST /stores/{id}/products/lookup {keys}` | Scheduling | Bulk enrichment of a validation response by variant (MRN + station + daypart) or product id |
| `GET /products/{id}/variants` · `PATCH /products/{id}/variants/{variantId}/values?level=` | UI | A product's variants; overrides on one variant |
| `POST /products` · `PATCH /products/{id}/values?level=` | UI | Custom items, overrides at a level |
| `POST /products/{id}/links` · `DELETE /products/{id}/links/{linkId}` | UI, ETL | Link, relink, change priority |
| `POST /products/{id}/refresh` | UI, admin | Update one projection from its sources now (F9b) |
| `POST /stores/{id}/products/archive {productIds}` · `POST /stores/{id}/products/restore {productIds}` | UI | Archive now / Restore (§10.5, §10.6); refuses products in use and lists where |
| `POST /stores/{id}/products/{productId}/keep` | UI | Keep longer: 7 days from today, for a product that's Archiving soon (§10.5, §10.6). Refused for others |
| `GET /companies/{id}/products?review&unused` | Studio | Products to review, in-use ones first, or not used for that many days; with last used and the stores using them now |
| `POST /products/{id}/request` | UI | Send, or send again, for approval |
| `POST /products/{id}/approve {stores \| all}` · `POST /products/{id}/decline {reason}` | Studio | Decide on a waiting product (§10.6) |
| `POST /products/{id}/replace {with, keepPrice}` | Studio | Use an existing product instead, at the store that made this one |
| `GET /products/{id}/uses` · `POST /products/{id}/archive {from: now \| tomorrow, reason}` | Studio | Where it's in use; archive it everywhere, even in use. Only for products made in WAND |
| `GET /stores/{id}/catalog?source&unmapped` | UI | Staging catalog at a location (often the lab store) |
| `POST /concepts/{id}/maps` | Brand manager; a location when allowed | Map POS items to concept projections; covers every store on that POS |
| `POST /concepts/{id}/products/from-catalog` | Brand manager; a location when allowed | Make a brand item from a staging catalog item |
| `PATCH /stores/{id}/sources/{source}` | UI | Make a POS active, change its priority |
| event `product.changed` | → Scheduling | `{product_id, store_ids, attributes, level}` |

### 12.2 ETL server

| Request | Caller | Does |
|---|---|---|
| `GET /source-menu?store&dates&mode[&mealPeriod&station]` | Scheduling | Dated Webtrition items in the sort standard; `mode = cached \| fresh` (F2b); each day with `fetched_at` and validation state |
| `POST /validate {store, dates, items, mode}` | Scheduling | Per item per day: availability, bound `menu_item_id`, that day's values, validation state |
| `POST /refresh {store, source, dates}` | UI, jobs | Force fresh (F2b); returns the result, or `limited` with `next_allowed_at` |
| `GET /sync-status?store` | UI | Per source: last pull, last success, next due, next allowed, error |
| `PUT /sync-policies/{source}[?store]` | Admin | Change a source's policy (§5.2) |
| `POST /seed {store[, menuCollectionId]}` | Setup, F1b | Seed one menu template (F1) |
| `POST /harvest {productId}` | Product DB (F9b) | Harvest one product's links now |
| `GET /sites` | Admin | The stores that have been switched, with state, last request and last error (§5.8). The page adds the rest from WAND's integration settings |
| `GET /sites/{store}/history[?result]` | Admin | The store's requests, newest first, and its switch changes (D140) |
| `POST /sites/{store}/test {date}` | Admin | Test request: fetch and check one day, save no items; `409` when the store is off or a request is running |
| `PUT /sites/{store} {enabled}` | Admin | Switch a site on or off; `409` past `max_enabled_sites` or when its unit or location number is missing |

### 12.3 Scheduling

| Request | Caller | Does |
|---|---|---|
| `GET /targets/{id}/weeks/{weekStart}` | UI, API | F5: open (create if needed), resolve, return |
| `GET /targets/{id}/default-week` · `PATCH …` | UI | Core Menu and its edits (F7) |
| `POST/PATCH/DELETE /targets/{id}/weeks/{weekStart}/items` | UI | Add, change, hide, pin items, per day (`days`: one or more; Every day sends all seven, §4.8); Webtrition items carry `variantId` (or station + daypart); omitted, it is inferred per F8 or refused with `422 variant_required` listing the choices; a duplicate returns `409 duplicate_item` |
| `POST /targets/{id}/weeks/{weekStart}/copy` · `/recur` | UI | Copy, paste, recurring |
| `GET /targets/{id}/available?date&daypart` | UI | What can be scheduled: the date's validation response, enriched (Webtrition), or products (retail); each with link state |
| `GET /targets/{id}/links?from&to` | UI, support | Variant day links for the target's scheduled items, per date |
| `GET /menus?target&date[&daypart]` · `GET /menus?target&from&to[&daypart]` | Devices, signage, public API | Any date or range up to 31 days (F13, §12.4): past from `shown_menus`, today to next week from `resolved_menus`, later dates resolved on demand; ETag = hash, `304` when unchanged |
| `GET /targets/{id}/offline-package[?version]` | Offline devices | Current package (§12.5); `304` when the device already has it |
| `POST /devices/{id}/heartbeat {version \| hash}` | Devices | Report what the device has (F15) |
| `GET /targets/{id}/shown?date[&daypart]` | UI, support | Every version sent for a past day |
| `GET /changes?store&since=<seq>` | Polling endpoints | Changes since a sequence number |
| `POST/DELETE /subscriptions` | Endpoint setup | Register a webhook (§5.5) |

### 12.4 Menu response format (devices, signage, partners)

One shape for one date or a range. Attributes are trimmed to the target's attribute profile (D51).

```json
{
  "target": { "id": "…", "kind": "label", "externalId": "<AIMS label id>", "attributeProfile": "label_2in" },
  "timezone": "America/Chicago",
  "hash": "<combined hash of every day and daypart below>",
  "days": [
    {
      "date": "2026-12-04",
      "schedule": { "source": "default", "weekStart": "2026-11-29", "edited": false },
      "dayparts": [
        {
          "daypart": { "id": "…", "name": "Lunch", "starts": "10:30", "ends": "14:00" },
          "hash": "9f2c…",
          "resolvedAt": "2026-11-25T14:05:12Z",
          "items": [
            {
              "position": 1,
              "productId": "…",
              "kind": "webtrition",
              "name": "Chicken Tenders",
              "price": "7.50",
              "icons": ["…"],
              "brand": { "slug": "taco-corner", "name": "Taco Corner", "logoUrl": "…", "logoDarkUrl": null },
              "options": [
                { "groupId": "…", "name": "Extras", "kind": "add_on", "showAs": "callout", "min": 0, "max": null,
                  "items": [ { "productId": "…", "name": "Bacon", "price": "1.50", "priceEffect": "add", "priceWith": "9.00",
                               "calories": 80, "caloriesEffect": "add", "allergens": [] } ] }
              ],
              "link": { "state": "linked", "menuItemId": 123456 },
              "freshness": { "state": "validated", "fetchedAt": "2026-11-25T14:04:58Z" }
            },
            {
              "position": 2,
              "productId": "…",
              "kind": "custom",
              "name": "Soup of the Day",
              "price": "4.25",
              "link": null,
              "freshness": null
            }
          ]
        }
      ]
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `days[].schedule.source` | Where that day's scheduled items came from: `default`, `week` (its own schedule) or `recurring`. Informational; devices can ignore it. |
| `days[].dayparts[].hash` | Changes when that day and daypart change; lets a device refresh only what changed |
| `hash` | Combined hash; send as `If-None-Match` for a `304` |
| `items[].kind` | `webtrition`, `retail` or `custom` |
| `items[].link` | Webtrition only: `planned`, `linked` or `missing`, and the menu item id when linked |
| `items[].brand` | `{ slug, name, logoUrl, logoDarkUrl }` as it applies at the store, or `null` when the station has no brand |
| `items[].parts` | A combo's parts in order: `{ productId, name, quantity, calories, allergens }`. No part has a price here |
| `items[].options` | Option groups with at least one option turned on, except `hidden` ones. `priceWith` is the item's price with that option, so a design needs no math of its own |
| `items[].priceRange` | `{ from, to }` when a required choice sets the price; `price` is then `null`. `caloriesRange` works the same way |
| `dayparts[].options` | Groups shown as `menu`: sent once, with the `productIds` they apply to |
| `items[].freshness` | Webtrition and POS-sourced values: `validated`, `stale`, `unvalidated`, `limited`, with the fetch time |
| Attribute fields | Only those in the target's attribute profile (name, price, icons, calories, allergens, description, nutrition, out_of_stock, parts, options …) |

Past days carry `"schedule": { "source": "shown" }` and the version that was sent. A daypart that runs
past midnight is listed under the date it starts on.

### 12.5 Offline package (retail devices that may lose connection)

For targets with `delivery = 'offline'`. The device stores the package and applies it for any date
while offline.

```json
{
  "target": { "id": "…", "kind": "zone", "attributeProfile": "signage" },
  "version": "a41e…",
  "timezone": "America/Chicago",
  "weekStartsOn": "sun",
  "builtAt": "2026-11-25T14:10:00Z",
  "horizonDays": 56,
  "pattern": {
    "source": "default",
    "dayparts": [
      {
        "daypart": "Lunch",
        "hours": { "sun": ["11:00","15:00"], "mon": ["10:30","14:00"], "tue": ["10:30","14:00"],
                   "wed": ["10:30","14:00"], "thu": ["10:30","14:00"], "fri": ["10:30","14:00"],
                   "sat": ["11:00","15:00"] },
        "items": [
          { "position": 1, "productId": "…", "name": "Whopper",       "price": "6.49", "days": ["sun","mon","tue","wed","thu","fri","sat"] },
          { "position": 2, "productId": "…", "name": "Fish Sandwich", "price": "5.99", "days": ["fri"] },
          { "position": 3, "productId": "…", "name": "Taco Tuesday",  "price": "1.99", "days": ["tue"] }
        ]
      }
    ]
  },
  "exceptions": [
    { "from": "2026-12-20", "to": "2026-12-26", "source": "week", "days": [ "…same shape as §12.4 days…" ] }
  ],
  "validUntil": null
}
```

**Device rules for any date, offline:**

1. If an exception covers the date, use that exception's day.
2. Otherwise use the pattern: for each daypart, keep items whose `days` include the weekday, in
   `position` order.
3. Switch dayparts by that weekday's `hours`, in `timezone`. A daypart whose end is earlier than its
   start runs past midnight and belongs to the day it starts.
4. When online: `GET /targets/{id}/offline-package` with the stored version (`304` if current), and
   `POST /devices/{id}/heartbeat` with the version in use.

Offline limits: out-of-stock and POS price changes wait until reconnect; Webtrition Auto items
are only sent as finished days inside the horizon; `validUntil` is set only when something
unpredictable ends the pattern.

### 12.6 Errors, paging, rate limits and edit safety

- **Errors** use JSON problem details (RFC 9457) with a stable `code`:

| HTTP | `code` | When |
|---|---|---|
| 400 | `invalid_range` | Range over 31 days, `to` before `from`, bad date |
| 401 | `unauthenticated` | Missing or expired credential |
| 403 | `forbidden` | Credential lacks the scope or the store / target |
| 404 | `not_found` | Unknown target, week, product |
| 409 | `version_conflict` | An edit sent with an out-of-date `If-Match` (someone else changed it) |
| 429 | `rate_limited` | Over the rate limit; `Retry-After` set |
| 200 | (state `limited`) | A forced refresh the source policy refused; body gives `lastOkAt`, `nextAllowedAt` |
| 503 | `source_unavailable` | Only when a forced refresh fails **and** there is no cached data at all |

- **Paging:** list endpoints (`/changes`, catalog, search, links) are cursor-paged: `limit` (default 100,
  max 1,000) and `cursor`; the response gives `nextCursor`.
- **Rate limits (Proposed — confirm):** per device 60 requests a minute; per partner client 600 a
  minute; UI per user 300 a minute. `429` with `Retry-After`.
- **Edit safety:** week, Core Menu and scheduled item edits require `If-Match` with the version last read;
  a stale version returns `409` so two people can't overwrite each other.

## 13. Security and access

**Proposed — confirm** (all of §13).

### 13.1 Who calls what

| Caller | Credential | Can reach |
|---|---|---|
| **People** (Operator Hub users) | WAND sign-in (the existing Cognito user pool), short-lived JWT with role and scope claims | UI-facing endpoints, within their scope |
| **Devices** (signage players, label gateways) | Per-device token issued at registration, stored hashed, scoped to one store and its targets, revocable, rotated yearly | `GET /menus`, `GET /targets/{id}/offline-package`, heartbeat — read only |
| **Partners and integrations** | OAuth 2 client credentials per company, with scopes (`menus:read`, `changes:read`, `subscriptions:write`) | Read APIs and webhooks for their company's stores |
| **AIMS push** | A service credential held by the push worker; labels never call the API | Reads resolved menus internally; writes to AIMS |
| **Services** (ETL, product DB, scheduling) | Service tokens (or mTLS) per service | Each other's internal endpoints only |
| **Webhooks we send** | HMAC-SHA256 signature over timestamp + body, per-subscription secret | Receivers verify; requests older than 5 minutes are rejected |

### 13.2 Roles and scope

| Role | Scope | Can |
|---|---|---|
| Brand manager | Concept (or above) | Create and edit retail products, map POS items, set concept settings; edit or add item templates (§7.8); edit at concept level |
| Company admin | Company | Edit Webtrition and custom products at company level, translations, store settings; approve, decline and archive custom products (§10.6) |
| Store manager | Store | Schedules, Core Menu, store-level overrides; make custom products and send them for approval (§10.6); brand edits / brand items only when the concept allows |
| Viewer | Store or company | Read only |

The nearest level's value is used, and an edit higher up keeps it (D115). The role check decides who may edit at each level.

### 13.3 Data protection

- Row-level security on every table by company and store; services set the caller's scope per request.
- Source credentials (POS, Webtrition keys) live in a secret store; `store_sources.config` holds only a
  reference.
- Device and partner secrets are stored hashed; tokens can be revoked at once.
- Audit: every edit records who, when and the level (`updated_by`, `mapped_by`, change feed `reason`).

```sql
create table devices (
  id            uuid primary key,
  store_id      uuid not null,
  target_ids    uuid[] not null,             -- targets this device shows
  kind          text not null check (kind in ('signage_player','label_gateway','other')),
  token_hash    text not null,
  status        text not null default 'active' check (status in ('active','revoked')),
  registered_at timestamptz not null,
  rotated_at    timestamptz
);

create table api_clients (
  id            uuid primary key,
  company_id    uuid not null,
  name          text not null,
  secret_hash   text not null,
  scopes        text[] not null,             -- menus:read, changes:read, subscriptions:write
  status        text not null default 'active' check (status in ('active','revoked')),
  created_at    timestamptz not null
);
```

## 14. Service levels and monitoring

**Proposed — confirm** (targets).

### 14.1 Speed and availability targets

| Path | Target |
|---|---|
| `GET /menus`, one date, today through next week | p95 under 100 ms server time; `304` under 50 ms |
| `GET /menus`, range up to 14 days | p95 under 300 ms |
| `GET /targets/{id}/offline-package` | p95 under 200 ms |
| A date after next week (on demand) | p95 under 6 s (bounded by the ~5 s source wait), then the fallback |
| UI: open a cached week | p95 under 1 s |
| UI: open an uncached week | p95 under 6 s, with the fallback shown if the source is slow |
| Validation lag | 99% of active stores validated within `max_age` during their window |
| Source change to device | Change recorded within 60 s of the pull; pushed to the device within 2 min (p95) |
| Product edit to today's menus | Company-wide: within 2 min (p95). Concept-wide: today's menus within 15 min |
| Availability | Device read API 99.9% a month; edit and ETL paths 99.5% |
| Recovery | Point-in-time restore; data loss at most 5 min; back in service within 1 h |

### 14.2 What to measure

Validation lag per store; share of items `stale` / `unvalidated`; queue depth and wait by priority; job
failures per source; Webtrition response time; source-change-to-device time; webhook failures; fan-out backlog
(today, this week, next week); `304` ratio; API p95 per endpoint; offline devices by last report.

### 14.3 Alerts

| Alert | Fires when |
|---|---|
| Store stale | A store's validation has been past 2 × `max_age` during its window |
| Source failing | A source's error rate is over 20% for 15 minutes |
| Queue backing up | Forced or UI jobs wait more than 30 s |
| Fan-out behind | Today's re-resolves are more than 10 minutes behind |
| Webhook failing | An endpoint has failed for an hour (it's paused and its owner notified) |
| Retention failed | The daily retention job didn't finish |
| Device silent | An offline device hasn't reported in 24 hours (a report, not a page) |

## 15. UI representation

What the Operator Hub UI must show so it represents this design correctly. Copy shown here is
proposed; final wording and components follow the Operator Hub UI style guide (`CLAUDE.md` in `OpHub_Playground`).

### 15.1 Weeks

| Design | UI |
|---|---|
| A week that follows the Core Menu (no row, §4.7) | Week tile with the Core marker; "x of y labels differ from the Core Menu" counts targets whose week has its own row |
| A week with its own schedule (`edited = true`) | Override marker |
| A recurring week or occurrence | Recurring marker; the recurring control offers "every N weeks" and an optional end date |
| Editing the Core Menu | Says the change applies now to every week that follows the Core Menu |
| First edit of a week that follows the Core Menu | Says this week now has its own schedule; tile turns Override |
| Past weeks | Read only, shown from what was sent ("As shown") |

### 15.2 Items on a label or zone

| State | UI |
|---|---|
| `linked`, `validated` | Normal |
| `missing` | "Not on the source menu" for that day; Auto items don't show on the label that day, forced On items show flagged |
| `planned` (date not published) | The day says "Webtrition hasn't published this date yet"; items show "Planned" |
| `planned` (date not fetched) | "Not checked yet" (freshness `unvalidated`) |
| `stale` | A quiet flag with the last check time ("Checked 42 min ago") |
| `unvalidated` | "Not checked yet" |
| `limited` | "Refresh available at 2:00 AM" (from `nextAllowedAt`) on a refresh attempt |
| Custom and retail items | No source flags |
| Variant needs a look (`review`) | "Choose station" action on the item and a count on the label: action needed |
| `missing` with `moved_to` | "Now at Deli · Lunch" (or "Now served as Bowl") with a one-click swap |
| Day strip | Outline on days the source offers the item (linked days); fill on days it's used |

### 15.3 Adding items and search

- The pick list for a Webtrition target and date is that date's validation response, with WAND names
  and prices.
- Search results show items that aren't on that day's menu as prominently as those that are, marked.
- On a date Webtrition hasn't published, there is no pick list: the day says so, and search is offered
  with each product's usual weekdays and meal periods as a hint. Never show a predicted menu.
- Custom quick add runs the name check and offers ingredient, allergen and icon chips.
- Adding a Webtrition item asks for station + daypart only when logic can't choose (F8); the page's
  daypart is preselected and changeable.
- Adding on a day adds it to that day only; adding in Every day adds all seven, Auto (§4.8). On the
  other days an item added on one day isn't on the page: the pick list offers it like any product, on
  that day's menu or not.
- **All pages** (every daypart page of the target at once) adds to every page, following the product's
  own daypart where a page's daypart doesn't serve it (§4.9). The pick list says where it goes before
  the tap ("Adds to all 4 pages · follows Breakfast"); a followed item carries a "Follows Breakfast"
  tag. Items on a page that aren't offered in scope (that day; in Every day, on no day) are listed
  under a collapsed **Not available**, where On shows them anyway.
- A single serving location (station + daypart) is chosen for the person, never asked (D71).
- Every day shows each item once with its seven days, and Mixed where the days differ.

**One Served at per station or section (D129).** Webtrition and custom items show the same list: one row per meal station,
or per section for a custom item, with its dayparts, days and price. For a coffee made in WAND:

| Served at | Dayparts | Days | Price |
|---|---|---|---|
| Any section | All | Every day | $3.00 · Breakfast $2.50 |
| Outdoor | Lunch, Dinner | Every day | $3.50 |

**Section is the word for custom items (D135).** A Webtrition meal station can stand for a place, a brand, a menu, a zone on
a menu, a category or a promotion, so "station" is too narrow for a store naming its own. Webtrition items keep "Meal
station", and the list is headed *Served at* for both. It's a wording difference only: both are stored the same way (§7.2).

**The list only shows; Edit changes (D134).** It looks the same for both kinds of item: a daypart heading with its rows
under it, each with its days and price. A section in several dayparts is listed once, under a heading naming them ("Lunch,
Dinner", or "Every daypart"). Rows don't expand. When viewing an item, picking a row shows its details below. On the
edit page, picking a row opens its edit window: for a custom item, the section, its values, and its dayparts with their own
days and values.

**One Edit button and one Save (D137).** Both kinds of item have a single Edit, which opens the whole item. If a row was
picked first, the page opens at Served at with that row highlighted; otherwise it opens at the top. A row's edit window ends
with Done, and nothing is saved until Save on the page. Cancel changes nothing anywhere.

**A blank value uses the next one up:** daypart, then station or section, then the item. The screen says where each value
comes from, with Local tags and a way back (§6.3).

**Price is edited at the top only when it's the same everywhere (D136):**

| | At the top of the edit page |
|---|---|
| **One price** at every station or section and daypart | Editable. The new price applies everywhere it's served |
| **Prices differ** | View only: the lowest and highest ("$9.99 – $10.49"), "Differs by station" (or section, or daypart), and a link to Served at, where each is changed |

- So nobody replaces a price they can't see. It switches as people edit: once the prices match, the top is editable again.
- Applying one price everywhere clears the prices of its own that a row or daypart had at the level being edited.
- A missing price ($0.00) counts as different, which shows the station that has none. In two stores' menus, 51 items had
  different prices, and 44 of them had a $0.00 among them.
- Names and descriptions stay editable at the top. A line there says how many stations or sections use them.
- This is about editing at a store. A company or concept price follows normal inheritance (§6.3, D138).

| | Webtrition item | Custom item |
|---|---|---|
| **Rows come from** | Webtrition's menu | WAND: one row, Any section, when the item is created. People change it or add others |
| **Station or section, dayparts, days** | View only | Editable |
| **Name, price, description** | Editable | Editable |
| **Remove a daypart or row** | Only Webtrition | Yes; at least one section stays, with at least one daypart. To stop using the item, archive it |

- **Section is what tells an outdoor menu from an indoor one.** Webtrition makes a station for Outdoor, so an item can be at
  Grill and at Outdoor with different prices. Custom items do the same with sections.
- **Someone who never touches it has one row:** Any section, every daypart, every day.
- **Any section works like any other row.** It can have its own name, price and description, be changed to a named section,
  or be removed once there's another. An item that's only sold outdoors has just an Outdoor row. Changing a row's section
  keeps its dayparts, days and values, and the item stays on its labels.
- **The section list** is one list for the store: its Webtrition meal stations, shown as a group, plus any it adds, matched
  by name (§6.1). If a menu drops a station, custom items keep it and its values.
- **Adding a section** starts with the dayparts it already serves, or all of them when that isn't known.
- **A different portion is a different item,** as in Webtrition, so custom rows have no portion of their own.
- **Which one a label uses:** the row naming its section, then Any section. If several could fit, the person picks (§6.1).
- **Removing keeps the values (D130).** Tick the daypart or add the section again and its days and prices are back.
- **A daypart the store adds later** is ticked by itself on Any section, until someone unticks one there.

Stored, each row is still one variant per daypart, the same as Webtrition's; the row's own values are kept once (§7.2).
In five weeks of menus at two stores, no Webtrition item was at the same station in two dayparts, so its rows nearly always
hold one. The price did differ between stations for the same portion.

**Removing a daypart or section that's on labels or signs asks first (D131):** "On 2 Breakfast labels. Remove it there too, or
keep it?" Kept, it uses the next values up: Any section's when it has that daypart, else the item's own. Cancel changes nothing.

**Custom items in the pick list (D128).** The list is filtered by day and daypart from the page someone is on, and custom
items are matched on their entries, as Webtrition items are.

- **So a new custom item is always listed** until someone narrows it. Someone who never touches Served at sees every item,
  everywhere.
- **Entries say where an item is offered, not where it's scheduled.** Placing it is still its schedule (§4.9), and it stays
  On or Off. When it's added, they're the starting point: added in Every day it's on for that daypart's days, and All pages
  adds it to the pages of its dayparts. Changing an entry's days later doesn't change labels it's already on.
- **An item on a page uses that station or section and daypart's values** for its name, price and description (above).
- **They never block.** On another day the item is under Not available, where "Add anyway" works; in another daypart,
  search says where it is ("1 more in Lunch").
- **The station filter always starts on All.** It's only ever narrowed by the person, never by how they got to the list.
  Picking one shows the custom items that name it and hides those only at Any section; clearing it brings them back. It's
  called Section when it includes sections the store added.
- **Filters appear only when the items have them.** With no Webtrition stations and no named sections there's no such
  filter, and custom items are listed with everything else.

### 15.4 Freshness and sources

- A "Refresh now" action that respects the source policy and shows `limited` when refused.
- Sync status per source: last pull, last success, next due, next allowed, last error.
- A week that isn't ready says "Building your menu" and fills in day by day (§5.8).
- `expected` items are labeled Expected. If validation removes one that is scheduled, it's flagged `missing`.
- Admin's site list shows which stores are switched on (§5.8).

### 15.5 Retail and devices

- Staging catalog with unmapped count; map to a projection; "Make brand item" only when the concept
  allows it.
- Per store: which POS is active and its priority.
- Device status: online menu hash or offline package version, last seen.

### 15.6 Product cards: sizes and variants

- A product card shows the product (one portion or size) and its variants (station + daypart), with
  links to its other sizes (same `family_key`: Cup / Bowl, Small / Medium / Large).
- Viewing says which: the product or one variant. Editing is one page for the product, with its variants under Served at
  (D137). A variant shows which values it overrides.
- **On screen, variants are "Served at".** "Variant" is the data term and isn't shown to staff: the
  list is headed *Served at* and has one row per station, or per section for a custom item, with its dayparts inside
  (§15.3). Counts are of rows ("Served at 3"), and a row's edit window is "Edit for Grill". Avoid "serving", which
  means serving size in nutrition.

### 15.7 Archived products

- When a menu template ends, Products says so once: "Menu template {name} ended · 312 products archiving soon ·
  View them", with the policy in one line ("Products no longer on any menu are archived after 7 days. They
  come back if a new menu serves them. They're deleted 30 days later, or after a year if they have edits.").
- An **Archived** view lists archived products with **Restore**, an "Has edits" marker, and "Deletes on
  {date}".
- Products still in use aren't archived; they're listed as needing attention ("Its menu has
  ended").
- **Archive now** (by hand) confirms first (the count, and the ones in use that stay), then archives. Only Studio can archive a
  product that's in use, and only one made in WAND (§10.6).
- **Archiving soon** lists every product in its 7 days, soonest first, with the day it will be archived. The same tag is on the
  product everywhere it's listed. Actions: Add to a label, Keep 7 more days and, for a custom product, Resend request.
- On screen the word is "Archived", never "stale" (`stale` is a freshness state, §5.3).

### 15.8 Approving custom products (Studio)

- A custom product shows **Waiting for approval**, **Approved** or **Declined** in both apps. In Operator Hub that never stops a
  waiting product from being used.
- Studio's Products page has **To review**, with a count. Each row shows the store, who made it and when, where it's in use, its
  allergens, and when it will be archived. In-use products are first and marked.
- Allergens typed by hand say so ("Entered by {name}, not reviewed") until the product is approved.
- The review offers Approve, Decline, Use an existing product, and Archive now. Products with a similar name are shown beside it.
- The store sees the answer on the product and in its notices, with the reason when it's declined.

## 16. Requirements

Testable requirements. Each traces to the section, flow or decision that explains it. "Must" is
required for the phase named in §17.

### 16.1 Infrastructure (`R-INF`)

| ID | Requirement | Acceptance | Trace |
|---|---|---|---|
| R-INF-1 | Three services with separate data: ETL, product database (behind its service API), scheduling | No service reads another's tables directly | §2, I1, I4 |
| R-INF-2 | The ETL runs always on, with a durable job queue, priority order, per-source rate limiter and single-flight | Forced and UI jobs run before validation; duplicate requests share one source call | §5.4, I2, I9 |
| R-INF-3 | Sync policies are data; changing one takes effect without a deploy | Change PAR to two pulls a day; the scheduler follows it | §5.2, D25 |
| R-INF-4 | The core runs without Airflow; Airflow, if used, runs only the daily batch | No request waits on an Airflow run | §3, D41 |
| R-INF-5 | Events between services (`product.changed`, `menu.source_changed`) | A product edit reaches today's menus without polling | I7, F9 |
| R-INF-6 | Change feed, signed webhooks and ETag polling for endpoints | A source change reaches a webhook within the §14 target | §5.5, F12 |
| R-INF-7 | Short-lived memory cache for dates after next week | A repeat request inside `max_age` doesn't resolve again | §5.7 |
| R-INF-8 | Per-tenant fairness in the queue | One company's fan-out doesn't delay another's validation past `max_age` | §10.4 |
| R-INF-9 | Services are stateless and scale out; jobs are idempotent | Two workers given the same job produce one result | §10.4 |

### 16.2 Database (`R-DB`)

| ID | Requirement | Acceptance | Trace |
|---|---|---|---|
| R-DB-1 | Tables, columns, keys and checks as defined in §7–9 and §13.3 | Migration matches the definitions | §7–9 |
| R-DB-2 | Three schemas: `product`, `etl`, `schedule` | Each service's tables live in its schema | I8 |
| R-DB-3 | Date-keyed tables partitioned weekly by date | `source_menu_items`, `variant_day_links`, `resolved_menus`, `shown_menus`, `menu_change_feed` are partitioned | §10.3, I13 |
| R-DB-4 | Dated Webtrition rows hold no nutrition or allergen detail | `source_menu_items` has `detail_hash`, no detail columns | §8, D35 |
| R-DB-5 | Weeks that follow the Core Menu have no row | Opening such a week inserts nothing into `menu_weeks` | §4.7, D42 |
| R-DB-6 | Row-level security by company and store on every table | A store user can't read another store's rows | §13.3 |
| R-DB-7 | Retention per §10.1 runs daily | Partitions older than their window are gone after the job | §10 |
| R-DB-8 | Edits use row versions for `If-Match` | A stale edit returns `409` | §12.6 |

### 16.3 ETL and freshness (`R-ETL`)

| ID | Requirement | Acceptance | Trace |
|---|---|---|---|
| R-ETL-1 | Seed one menu cycle at setup and when a new template becomes active | A new store has projections for its cycle; a new template triggers one seed | F1, F1b, D29 |
| R-ETL-2 | Here-and-now validation pulls one day on each store's policy | Today is re-pulled every 15 min for Webtrition inside its window | F2, D24 |
| R-ETL-3 | Uncached dates are pulled on demand with a ~5 s wait, then fall back | A week 3 weeks out loads; with Webtrition blocked it shows `expected` inside the menu's range, otherwise `unvalidated` | F2b, D27 |
| R-ETL-4 | Forced refresh respects the policy | A forced PAR pull after the daily one returns `limited` with `nextAllowedAt` | F2b, D25 |
| R-ETL-5 | Source outages keep the last data, marked `stale` | Block the source; menus still return, flagged | §5.3, D26 |
| R-ETL-6 | Change detection by hash; only changes trigger re-resolving | An unchanged pull writes only `fetched_at` | §5.4 |
| R-ETL-7 | Every new Webtrition MRN + portion becomes a company projection; every new station + daypart for it becomes a variant | A new portion appears in `location_products` as its own product, and a new station for it as a variant, after the pull that saw it | D9, D60, D64 |
| R-ETL-8 | POS items wait in the staging catalog until mapped | A new unmapped POS item creates no product | F3, D20 |
| R-ETL-9 | Allergen menus included on every menu item and menu list call (`allergenMenus: "All"`) | Retail Allergen menus return items | §5.1, F1 |
| R-ETL-10 | POS items with size modifiers become one catalog entry and projection per size, grouped by `family_key` | A fountain drink with S/M/L gives three catalog entries and, once mapped, three projections | F3, D65 |
| R-ETL-11 | Webtrition jobs run only for stores switched on in the site list, checked by the ETL | A job for a store that is off is refused; switching on a second site returns `409` during the build stage | §5.8, D80 |
| R-ETL-12 | One store and one day per Webtrition call; only failed days are retried | Block one day of a week: the other six are saved, and only that day is asked for again | §5.8, D76 |
| R-ETL-13 | An empty day never replaces a saved day until a second live check agrees | Return an empty success for a day with items: the saved items stay | §5.8, D77 |
| R-ETL-14 | This week and next are pre-built overnight for switched-on sites | The first open of the morning reads the cache; no source call is waited on | F11, D75 |
| R-ETL-15 | Expected days come from stored dates and stop at the menu's end date | A week inside the range shows Expected items; the day after the end date shows none | §5.8, D78 |
| R-ETL-16 | A new menu is found by the direct menu list check and loaded at once | Add a menu at a test store: it is seeded after the next check, this week's days first | §5.8, F1b, D83 |
| R-ETL-17 | A failed, empty or single menu list check never archives products | Return an empty menu list once: nothing changes state | §5.8, D86 |
| R-ETL-18 | Every Webtrition request for a site is recorded, including failed ones, with no menu content or keys | Block the source and send a test request: the history shows Failed with a reason | §5.8, D140 |
| R-ETL-19 | A day with more than 1,000 items is saved whole | Load a day of 3,114 items: all of them are saved, or none | §5.8, D145 |
| R-ETL-20 | A combo is one item with its own price, and never gives that price to a part | Load a combo of three parts at $14.00: one combo at $14.00, and three products with no price from it | §6.1, §7.10, D146 |
| R-ETL-21 | A new item is never saved without its full detail | Add an item and fail its station's request: the saved menu stays as it was, and the next check adds the item with its allergens | §5.8, D147 |
| R-ETL-22 | A POS item's modifier groups arrive as option groups, turned off | Pull an item with sizes, flavors and "no tomato": sizes become items, the others option groups with nothing shown. Add a flavor in the POS: it arrives turned off | F3, §7.10, D155 |

### 16.4 Products (`R-PD`)

| ID | Requirement | Acceptance | Trace |
|---|---|---|---|
| R-PD-1 | Value order per attribute: this-day override (scheduled item), store, company, concept, the source named on the item, then linked sources in priority order | A POS at priority 2 supplies out_of_stock, which Webtrition doesn't map | F6, D12 |
| R-PD-2 | A higher-level edit keeps values applied below it; replacing them is a separate choice | A store has its own name and the company edits the name: the store's stays, other stores change. Replace local values: the store's changes too, and its old name is in the history | §6.3, F9, D115 |
| R-PD-3 | Retail projections are concept-owned; Webtrition and custom company-owned | Ownership checks in §7.2 hold | D22 |
| R-PD-4 | POS mapping once per concept covers every store on that POS | Map at the lab store; every store links | F4, D19, D21 |
| R-PD-5 | Webtrition products, per store: archived 7 days after no active or upcoming menu template contains them, or by hand; back to active when a template contains them again; never while in use | When a template ends, its products in no other active or upcoming template say Archiving soon that day and are gone from lists and quick add 7 days later; a new template with one, before or after that, brings it back with its edits | §10.5, F1b, D69, D167 |
| R-PD-9 | Archived products are purged 30 days after archiving, or 366 days for Webtrition products with edits. Per store, then company-wide when no store has them | An unedited product, Webtrition or custom, is deleted on day 30; a Webtrition one with a company translation is kept until day 366; one still referenced or on a menu is skipped and logged | §10.5, §10.6, D159, D167 |
| R-PD-10 | Items match across menus by product and by station and daypart name | Replace a menu with a copy that has new station IDs: scheduled items stay `linked` and keep their local prices | §6.1, D91 |
| R-PD-11 | Allergens shown follow the store's list, in alphabetical order, at-risk ones included | "Milk, Gluten, Soy*, Mustard" shows "Milk, Soybeans" in the US and "Milk, Mustard, Soybeans" in Canada | §7.7, D93, D94 |
| R-PD-12 | Blocked or missing allergen data is never shown as none | An item with "Ask Us" shows that text. Lettuce, with ingredients and no allergen text, lists none. An item with neither shows as unknown | §7.7, D95, D158 |
| R-PD-13 | A station renamed during a running menu keeps its schedules and local values, and the next menu matches the new name | Rename a station with the same ID: items stay `linked`. Then load a menu with new IDs and the new name: still `linked` | §6.1, D98 |
| R-PD-14 | A station with no brand works like any other | Schedule, show and price an item from an unbranded station: no warning, `brand` is `null` | §6.2, D102 |
| R-PD-15 | Off-list station names are linked locally without changing the concept's rules | Add a store rule for an off-list name: that store shows the brand, other stores don't | §6.2, D103 |
| R-PD-16 | Source fields arrive as standard attributes, stored without display text | Map one source's `calories` and another's `Cals.`: both items have `calories` as a number, and a label writes them the same way | §7.8, D108 |
| R-PD-17 | An unmapped source field is listed and never shown | Add a new field to a source: Admin lists it as unmapped, items don't change | §7.8, D109 |
| R-PD-18 | A price moved to the POS on one item never falls back | Move the price: the POS price shows and Webtrition still controls the rest; remove the POS price: no price, flagged. Moving allergens is refused | §7.8, D111 |
| R-PD-19 | A custom item takes the template of the items beside it | Add a custom item to a Webtrition label: it offers the Webtrition attributes | §7.8, D110 |
| R-PD-20 | A concept's template edit affects only that concept, and WAND's other changes still reach it | Two concepts use one WAND template; one removes an attribute: the other keeps it. WAND adds an attribute: both get it. A store-level user can't edit templates | §7.8, D112 |
| R-PD-21 | Every inherited setting can be locally applied and reverted | For a product value, brand, station rule, source map line, template attribute and item source: apply locally, change the level above, revert: the new value from above shows | §6.3, D113 |
| R-PD-22 | Adding an attribute to a template changes nothing on screen until a design uses it | Add one to a WAND template: labels and their hashes stay the same | §7.8, D114 |
| R-PD-23 | A translation made at one store is inherited by the company's other stores | Translate at store A: store B shows it. Edit it at the company: B changes, A keeps its own. Revert at A: A shows the company's. A second translation at B stays at B. Before the company edits it, a correction at A reaches B; after, it doesn't | §7.9, D117, D119 |
| R-PD-24 | A locked attribute can't be changed below the concept | Rename a brand's item at a store: refused, in the UI and the API. Its price differs between two stores | §7.9, D118 |
| R-PD-25 | A POS pull never creates a retail item | Pull a catalog with new items: they appear in the staging catalog only | §7.9, F3, D118 |
| R-PD-26 | A retail item can have its own values at a location group | Give an item another name at Drive-thru + All day: a sign there shows it, the dining room sign shows the item's own name | §6.4, D122 |
| R-PD-27 | Values can't be set on a device, menu or position | Only the item and its Served at pairs accept a value; moving a Webtrition label to another location group doesn't change its items' names or prices | §6.4, D122 |
| R-PD-28 | A meal station's rule gives an item its brand, menu and position; one without a rule still works | "burgers - sides" lands in Sides on the Burgers menu with the brand's look; an item from "salad" is listed as not positioned and can still be scheduled | §6.4, D124 |
| R-PD-29 | A store with no categories or rules can build every menu by hand | Items with no category: place them on a sign with positions and on one without; both show what was placed, in order, with no suggestions or warnings. Add a rule later: placed items stay put | §6.4, D125 |
| R-PD-30 | A combo is matched by its name and parts | Load it again in a new menu: still `linked`. Swap its dressing: a new combo, and the old one is `missing` | §6.1, D151 |
| R-PD-31 | The price order is local edit, sent price, rule; a missing price is never guessed | A pretzel and drink deal at $1.00 off is $6.00. Send a price of $5.75: that shows. Remove it and the drink's price: no price, flagged | §7.10, D150 |
| R-PD-32 | A combo's allergens, calories and icons come from its parts | Parts with "Milk", "Eggs*" and lettuce: "Eggs, Milk". Add a part with no allergen text or ingredients: unknown. One part without calories: no total. One part not vegan: no vegan icon | §7.10, D153 |
| R-PD-33 | An option's allergens never mix with the item's | Turn on Add cheese: Milk is sent with the option, and the item's own allergens don't change | §7.10, D153 |
| R-PD-34 | Each effect gives the right price | Base $5.00: add $1.50 gives $6.50, subtract $0.50 gives $4.50, replace with $5.50 gives $5.50, none gives $5.00. A required 1 egg $4.50 or 2 eggs $5.50 with no base shows $4.50 to $5.50 | §7.10, D152 |
| R-PD-35 | Turning an option on changes only the targets that use options | Turn on Texas size: a sign with `options` gets it, a label without keeps the same hash | §7.10, D154, D155 |
| R-PD-36 | A store turns options on and off for itself | The owner has Texas size off. Store A turns it on: only A's menus show it. The owner changes it for everyone: A keeps its own until it reverts. Lock the group: A's change is refused, in the UI and the API | §7.10, D157 |
| R-PD-37 | A waiting custom product is usable at once and archived after 7 days not in use | Make one and use it nowhere: archived on day 7, deleted 30 days later. Put one on a label for a month: it stays. Remove it: archived 7 days after that | §10.6, D159–D161 |
| R-PD-38 | Resending or Keep longer restarts the 7 days | On day 6, resend: archived on day 13, and Studio shows two requests | §10.6, D161 |
| R-PD-39 | Approved products and those made in Studio are never archived by themselves | Neither is used for a year: both are still active, listed under Not used in 90 days | §10.6, D159, D164 |
| R-PD-40 | Approving decides which stores have it, and Studio's edits reach the store that made it | Store A makes a soup. Studio renames it and approves it for A and B: both show the new name. A then sets its own price: a company price change reaches B, not A | §6.3, §10.6, D162, D166 |
| R-PD-41 | Only Studio archives a product in use, after seeing where | It's on two labels: a store's archive is refused and names them. Studio archives after today: both labels keep it today and lose it tomorrow, and the store is told why | §10.6, D163 |
| R-PD-42 | A duplicate can be replaced by an existing product | Replace it: its labels and schedules show the existing one, at the store's own price, and the duplicate is archived | §10.6, D165 |
| R-PD-43 | Names are unique per store, not per company | Two stores each make "Soup of the day": both work. Approve one for all stores: refused at the other, with the existing one offered | §10.6, D162 |
| R-PD-44 | Keep longer and use work the same for Webtrition and custom | A menu ends. On day 6 keep one of its products: archived on day 13. Put another on a label on day 3 and remove it a month later: archived 7 days after that. Both say "Not updated since" the menu's last day | §10.5, §10.6, D164, D167 |
| R-SCH-17 | A location group shows the menus scheduled for that day and daypart | Burgers Monday, Panini Tuesday at one location group: its screens change menu, and the drive-thru's hours don't affect the dining room | §6.4, D121 |
| R-SCH-18 | A Webtrition item follows the same schedule wherever it's placed; a custom item follows nothing | An All Day item on Breakfast and Lunch pages shows on both on All Day's days; off on one leaves the other. A custom item has only On and Off | §4.9, D126 |
| R-PD-6 | Name check before creating by hand | A duplicate custom name is refused | §7.2 |
| R-PD-7 | On-demand refresh of one projection | "Update" pulls the recipe and changes values | F9b, D31 |
| R-PD-8 | Variants inherit product values and can override them per level | A Grill + Lunch name override doesn't change Deli + Lunch; a product edit changes both where not overridden. Price follows R-UI-18 | §6, F6, D61, D136 |

### 16.5 Scheduling (`R-SCH`)

| ID | Requirement | Acceptance | Trace |
|---|---|---|---|
| R-SCH-1 | Webtrition scheduling works from the validation response | The pick list for a date equals that date's menu items for the meal period | §4.1, D32 |
| R-SCH-2 | Scheduled items never store a menu item id; links are stored once per variant and date | Two targets with the same variant on Dec 15 read one link row | §4.4, D67 |
| R-SCH-3 | `planned` becomes `linked` automatically when the date is published | A future scheduled item turns `linked` after the date is fetched, with no edit | §4.3 |
| R-SCH-11 | No predicted menus for unpublished dates (expected days stop at the menu's end date, D78); those days are recorded `not_published` and re-checked | A date with no Webtrition menu returns no pick list and a `not_published` day row | §4.3, D59 |
| R-SCH-4 | Scheduled items for a date: own schedule, then recurring, then Core Menu | The Thu–Mon example in §12.4 resolves per date | §4.7, F13 |
| R-SCH-5 | Core Menu edits apply at once to every week that follows it | Edit the Core Menu; next week (no row) shows it immediately | F7, D15 |
| R-SCH-6 | First edit of a following week creates its own schedule | The week gets a row and the Override marker | F7 |
| R-SCH-7 | Recurring weeks copy on first access and can end | An occurrence after the end date follows the Core Menu | §4.7, D43 |
| R-SCH-8 | Order freezes once a day is shown | A new item added after the first send goes to the end | F10, D3 |
| R-SCH-9 | Match by variant: MRN + portion + station + daypart | A move to another station or portion turns it `missing` with `moved_to` | D60, D64 |
| R-SCH-13 | No duplicate variant (or custom / retail product) on a daypart page; a chosen portion can settle the station | Adding the same item twice returns `409`; cup and bowl can both be placed | F8, D63 |
| R-SCH-12 | Every Webtrition scheduled item has a variant; logic infers it when it can; otherwise a person picks the station | Adding on a lunch page with one Grill variant needs no choice; a product suggested from two stations asks which one | F8, D62 |
| R-SCH-14 | One scheduled item per day: adding on a day creates only that day; Every day creates seven; turning a day off deletes it (suggested: `hidden`) | Add on Tuesday stores one row; Every day stores seven; turning Wednesday off deletes Wednesday's row | §4.8, F8, D66 |
| R-SCH-15 | A page using a brand or station suggests what it serves that day, and shows only what a person chose | Three labels use one brand that serves three pizzas and a side: each starts with no items and four suggestions; a pizza chosen on one label is marked as used on the others; a dismissed side stays off | §4.10, D106 |
| R-SCH-16 | A menu change never changes a label that uses a brand or station until a person chooses | Add an item to that station: it appears as a suggestion, and the label's content and hash stay the same | §4.10, D106 |
| R-SCH-10 | Past days are read from what was shown | Rename a product; last Tuesday still shows the old name | D40 |

### 16.6 APIs and devices (`R-API`)

| ID | Requirement | Acceptance | Trace |
|---|---|---|---|
| R-API-1 | `GET /menus` answers any date and ranges up to 31 days in the §12.4 shape | Past, cached and far-future dates all return | F13, §12.4 |
| R-API-2 | ETag / `304` on menus and packages | A repeat request with the hash returns `304` | §5.5 |
| R-API-3 | Each day reports its schedule source | A Core Menu day says `default` | §12.4 |
| R-API-4 | Attributes trimmed to the target's attribute profile | A 2" label gets name, price, icons only | §12.4, D51 |
| R-API-5 | Offline package with pattern, per-day items, hours per weekday, exceptions, version | A device applies Friday's items for any Friday offline | §12.5, F14 |
| R-API-6 | Devices report their version; deliveries are recorded | Reconnect writes a `package_deliveries` row | F15 |
| R-API-7 | Errors, paging, rate limits and `If-Match` per §12.6 | A 32-day range returns `400 invalid_range` | §12.6 |
| R-API-8 | Webhooks signed; receivers can verify | A tampered body fails verification | §13.1 |

### 16.7 Security (`R-SEC`), service levels (`R-NFR`), monitoring (`R-OBS`)

| ID | Requirement | Acceptance | Trace |
|---|---|---|---|
| R-SEC-1 | People sign in with WAND sign-in; roles and scope enforced | A store manager can't edit at company level | §13.1–13.2 |
| R-SEC-2 | Per-device tokens, hashed, scoped, revocable | A revoked device gets `401` at once | §13.1 |
| R-SEC-3 | Partner clients use client credentials with scopes | A client without `subscriptions:write` can't add a webhook | §13.1 |
| R-SEC-4 | Source credentials only in the secret store | No credential values in any table | §13.3 |
| R-NFR-1 | Meet the §14.1 targets | Load test at the §10.4 sizing meets them | §14.1 |
| R-OBS-1 | Measure the §14.2 metrics and fire the §14.3 alerts | Each alert can be triggered in a test | §14.2–14.3 |

### 16.8 UI (`R-UI`)

| ID | Requirement | Acceptance | Trace |
|---|---|---|---|
| R-UI-1 | Week tiles show Core, Override and Recurring per §15.1 | A following week shows Core; an edited one Override | §15.1 |
| R-UI-2 | Item states and freshness shown per §15.2 | Each state can be produced and is visible | §15.2 |
| R-UI-3 | Core Menu edits and first edits explain their effect | Messages appear as in §15.1 | §15.1 |
| R-UI-4 | Pick list from the validation response; search shows unavailable items as prominently | Matches §15.3 | §15.3 |
| R-UI-9 | Product cards show the product, its variants and its other sizes; edits say whether they apply to the product or one variant | Matches §15.6 | §15.6 |
| R-UI-8 | Dates Webtrition hasn't published show "not published yet", no pick list, search only | Open a week past the template's end date; no menu list appears | §4.3, §15.3, D59 |
| R-UI-10 | Single-day adds and Every day per §15.3 | Add on Tuesday: Wednesday's page doesn't list it, the pick list does; Every day shows it once with Mixed days | §15.3, §4.8 |
| R-UI-5 | Refresh now respects policy and shows `limited` | Matches §15.4 | §15.4 |
| R-UI-6 | Past weeks are read only and shown as sent | Editing controls are absent on past days | §15.1 |
| R-UI-7 | Retail mapping and device status screens per §15.5 | Matches §15.5 | §15.5 |
| R-UI-11 | Template-ended notice, Archived view with Has edits and delete dates, Archiving soon, Archive now per §15.7 | Matches §15.7. Both kinds of product are listed for the whole 7 days, with the same tag and day | §15.7, D68, D161, D167 |
| R-UI-12 | Following and All pages per §4.9 and §15.3 | A Lunch-only product added in All pages to a label with Breakfast, Lunch, Dinner pages is on all three, tagged "Follows Lunch" on Breakfast and Dinner, showing on Lunch's days; a product with one station there is added without a question; a custom product goes on every page of its dayparts (all by default) | §4.9, §15.3, D70–D72 |
| R-UI-13 | The product lists where it's used and can remove it | An item on three labels: the product lists all three with pages and days; removing two leaves the third, and both labels update | §4.9, D127 |
| R-UI-14 | Custom items work with the pick list's filters | A new custom item is listed on every daypart and day; set to Lunch, Mon–Fri it's listed there only, search finds it from Breakfast, and Add anyway works on Saturday. The list opens with station on All; picking Outdoor hides it, and shows it once it has an Outdoor row. Changing its days leaves labels it's on alone | §15.3, D128, D132 |
| R-UI-15 | Served at on a custom item | A new item has one row: Any section, every daypart, every day. Give Breakfast its own price: a Breakfast label shows it, Lunch shows the item's, and there's still one row. Untick and tick Breakfast: the price is back. The last section, and its last daypart, can't be removed. A daypart added to the store later is ticked on an item nobody has narrowed | §15.3, D129, D130 |
| R-UI-16 | Removing a daypart or section that's in use asks | Untick Breakfast on an item that's on 2 Breakfast labels: it names them. Remove takes it off both; Keep leaves it with the next values up; Cancel changes nothing. Removing a section does the same | §15.3, D131 |
| R-UI-17 | A custom item at its own section | Add Outdoor at $3.50: an Outdoor label shows $3.50, others the item's price. Give Outdoor Lunch $4.00: only Lunch there changes. Remove Outdoor and add it again: both prices are back. A menu without Outdoor leaves the row alone. Change Any section to Outdoor: it's the only row, with the same dayparts and days | §15.3, D129, D132, D135 |
| R-UI-18 | Price at the top only when it's common | Chicken at $9.99 and $10.49: the top shows the range, view only, and links to Served at. Set the second to $9.99: the top is editable, and $9.50 there changes both. A custom item with its own Breakfast price shows "Differs by daypart" | §15.3, D136 |
| R-UI-19 | One Edit, one Save | Pick the second station and tap Edit: the page opens at Served at with it highlighted. Change its price, tap Done, then Cancel: nothing changed. Do it again with a new name and Save: both are saved. Webtrition and custom items have the same single Edit button | §15.3, D137 |
| R-UI-21 | Studio reviews custom products per §15.8 | Three are waiting, one of them on a label: it's first and marked, and its allergens say they aren't reviewed. Decline it with a reason: the store sees the reason, the label keeps it, and it can't be added to another | §15.8, §10.6, D159, D162 |
| R-UI-20 | A company price follows inheritance | Company sets $9.50 on an item Webtrition sends at $9.99, $10.49 and $0.00. All three stations show $9.50. A store that applied $11.00 at one station keeps it there; revert it and it shows $9.50. The company's price field says the price comes from Webtrition | §6.3, D138 |

## 17. Build plan

Each phase is reviewed before the next starts.

| Phase | Builds | Done when |
|---|---|---|
| **0. Approve** | This document | Approved; status changed above |
| **1. Schemas** | `product`, `etl`, `schedule` schemas with §7–9 tables in the playground Supabase; hierarchy and one demo store | Migration applies cleanly; RLS stays open for the playground. Covers R-DB-1–5, R-DB-7 |
| **2. ETL Webtrition** (R-INF-2, R-INF-3, R-ETL-1–7, R-ETL-9, R-ETL-11–22) | `populate-menu-data` becomes the ETL: `seed` (F1), new template detection (F1b), sync policies, scheduler, queue and rate limiter, validate here and now (F2), cached / uncached / forced (F2b), `source-menu`, `validate` | First a small proof: one function, one lab day, one table, showing that Compass accepts calls from Supabase and a large day fits its limits. Then: one site switched on from Admin's list and seeded for one cycle; today re-validated every 15 min; a forced refresh and an uncached future week both work; projections in `location_products` |
| **3. Product DB API** (R-PD-1–3, R-PD-5–7) | RPC functions for §12.1 (search, upsert-from-source, overrides, links); `product.changed` via `pg_notify` | Search returns available and unavailable items; an override shows up in `location_products` |
| **4. Scheduling core** (R-SCH-*, R-API-1–4, R-API-7, R-INF-5–7) | Targets, Core Menu, weeks, scheduled items, `variant_day_links`, `shown_menus`; F5–F7, F10, F12, F13; `resolved_menus`, change feed, `GET /menus` with ETag; retention job (§10) | Existing demo schedules migrated and resolving the same as today's UI; a future-week scheduled item goes `planned` → `linked`; a source change during the day shows in the change feed |
| **5. UI switch-over** (R-UI-1–6, R-UI-11, R-UI-21, R-PD-37–44) | UI reads and writes through scheduling and product functions; approval, archiving soon and last used, which need schedules to know what's in use; week resolution moved out of `src/lib/weekSchedule.ts` / `deviceWeekProjection.ts` | Smart Labels and Products work on the new tables; old tables dropped |
| **6. Retail** (R-ETL-8, R-ETL-10, R-PD-4, R-UI-7) | `store_sources`, staging catalog, concept maps, items made at the concept (F3, F4), category autofill | Items made at a test concept and linked to a lab store's POS catalog; a retail sign is filled by hand, and another by category |
| **7. Signage zones and offline** (R-API-5, R-API-6) | `menu_targets.kind = 'zone'` with reported capacity and overflow; offline packages (F14) and device reports (F15) | A zone resolves a category menu; an offline device applies its package for a week without connection |
| **8. Production hardening** (R-SEC-*, R-NFR-1, R-OBS-1, R-API-8, R-INF-8, R-INF-9, R-DB-6, R-DB-8) | Authentication, row-level security, rate limits, monitoring and alerts, load test at §10.4 sizing | §14.1 targets met; alerts fire in tests |

**The first import build** is a smaller start on phases 1 and 2, in Studio's Supabase project, for the one store that's
switched on. It differs from the full design on purpose:

| Full design | First build | Why |
|---|---|---|
| Our own copies of concepts, companies and stores | WAND's concept, company and store keys (D141) | WAND owns that list; brands and the site list already use its keys |
| `product_links` between products and sources | None (D142) | A Webtrition product is its recipe number and portion. Links matter when a POS item can feed a product |
| Resolved values per store in `location_products` | Which products a store has, without values (D143) | With no edits yet, they would only repeat Webtrition's |
| Job queue, weekly date partitions | Neither (D143) | One store loads one day at a time |
| Keep longer, not archiving what's in use, and 366 days for products with edits (§10.5, §10.6) | None yet. The 7 and 30 days work as designed | Nothing can be edited or scheduled there yet |
| Validation runs in store hours plus lead time | 5 AM to 10 PM in the store's own time zone, changeable per store (D148) | Webtrition sends no hours, and most stores only have WAND's default "Closed" times |
| Shared part groups (§7.10) | A Webtrition combo is one item, with its parts in a simple list (`product_parts`) | Groups are for options, which come with the first POS |

**Playground migration notes:** `device_names` becomes `menu_targets.name`. `device_week_schedules` /
`device_schedule_items` become `menu_weeks` / `scheduled_items`: each item becomes one row per day it's
on (no `label_day_settings` row = `auto` on all seven days; an On row = `state = 'on'`; an Off row = no
row that day); MRNs become projections; the stored variant becomes `variant_id`. `product_local_values`, `product_display_names`,
`product_dayparts` become store overrides. `converge-custom` rows become custom projections.
`menu_items` and `product_availability` are dropped.

## 18. Decisions

| ID | Decision | Date |
|---|---|---|
| D1 | ~~Matched by MRN + portion + meal period; station not checked~~ Superseded by D60 | 11-24 |
| D2 | A different portion is a different item (superseded by D60, restored by D64) | 11-24 |
| D3 | Order freezes once a day is shown; new items go to the end unless they're the only item that could show | 11-24 |
| D4 | ~~Values inherit down; a higher-level edit wins and clears lower levels; stores have no say~~ Superseded by D115 | 11-24 |
| D5 | Brand managers edit at the concept or above; the company edits Webtrition and custom products | 11-24 |
| D6 | Signage zones report their own capacity and overflow rules | 11-24 |
| D7 | ~~Retail targets fill by category or by hand; signage zones need category fill~~ Superseded by D125 | 11-24 |
| D8 | Scheduling + validation is separate from the product database; the ETL makes all source calls | 11-24 |
| D9 | Every item is a projection; the ETL creates one for every new Webtrition item | 11-25 |
| D10 | Each store has an always-available location product set; stores are seeded with one menu cycle | 11-25 |
| D11 | The product database is reached through a service request API | 11-25 |
| D12 | Links fill attributes in priority order: link 1 supplies all it maps; each next link only what earlier ones don't map | 11-25 |
| D13 | Source data always flows in for mapped attributes unless overridden; each POS has an attribute map so POS can change | 11-25 |
| D14 | Out of stock is an attribute; display rules are out of scope | 11-25 |
| D15 | Core Menu edits process immediately; editing a week that only follows the Core Menu gives it its own schedule | 11-25 |
| D16 | Webtrition projections go inactive after two cycles unseen; retail projections don't. (Superseded by D68) | 11-25 |
| D17 | Retail projections come first, then links; a new POS is a mapping exercise, not an import | 11-25 |
| D18 | ~~Retail projections are seeded at the concept; a one-time import from the concept's first POS is optional~~ Superseded by D118 | 11-25 |
| D19 | POS mapping is done once at the concept, usually from a lab store; locations may make brand edits or brand items when allowed | 11-25 |
| D20 | Unmapped POS items stay in a staging catalog (the automatic import exception is gone, D118) | 11-25 |
| D21 | POS item ids are global across a concept | 11-25 |
| D22 | Webtrition and custom projections are owned by the company (translations for all locations); retail by the concept | 11-25 |
| D23 | Webtrition is the system of record for its items; WAND does site and company enrichment, validation and scheduling | 11-25 |

| D24 | Here-and-now validation pulls one day (today) on each source's sync policy; Webtrition about every 15 minutes, and it can be forced | 11-25 |
| D25 | Each source has a sync policy in data (interval, max age, min interval, quota, force allowed, window); POS limits like PAR's one sync a day are respected even for forced pulls | 11-25 |
| D26 | When a source is down or limited, cached data is used and marked stale; validation keeps trying per its requirement; menus never go empty | 11-25 |
| D27 | Future dates that aren't cached are fetched on demand with a short wait, then fall back to unvalidated projection data (D78: expected days first) | 11-25 |
| D28 | Validated changes reach endpoints automatically: change feed, webhooks, and ETag / since polling | 11-25 |

| D29 | Seeding runs at setup and when a new menu template becomes active; no scheduled re-seed. (Its "no nightly warm-up" part is superseded by D75) | 11-25 |
| D30 | Menu item validation keeps projections current after the seed; UI interaction refreshes planning data | 11-25 |
| D31 | A person can update a single projection on demand (e.g. to see a recipe change) | 11-25 |
| D32 | For Webtrition targets the scheduler works from the validation response; the product database enriches it and is the fallback | 11-25 |
| D33 | ~~Placements store product + meal period, never a menu item id; links are made per date in `menu_item_links`~~ Superseded by D66 and D67 (never a menu item id still holds) | 11-25 |
| D34 | Copy and recur copy scheduled items, never links (Core Menu: see D42) | 11-25 |
| D35 | Dated Webtrition rows are slim; nutrition and allergen detail is stored once per product | 11-25 |
| D36 | Retention per §10; date-keyed tables are partitioned by date so retention drops partitions | 11-25 |
| D37 | A week stores scheduled items only (product identity, day, position, this-day overrides); values are resolved at read time, for Webtrition, custom and retail items alike | 11-25 |
| D38 | Custom and retail scheduled items have no variant day links; they're always available and resolve from the product database | 11-25 |
| D39 | UI and API get the same answer for any date: past from what was shown, today to next week from the cache, later dates resolved on demand | 11-25 |
| D40 | What was sent to each target is kept as a compact record (`shown_menus`) for 8 weeks; past days are read from it, never re-resolved | 11-25 |
| D41 | Airflow is not used for the core (request path, validation, queue); it's acceptable only for light scheduled batch work | 11-25 |
| D42 | The Core Menu is followed by reference: weeks that follow it have no row and no copies; a week row exists only when that week has its own schedule | 11-25 |
| D43 | A recurring week copies its scheduled items into each week it lands on, on first access; it can have an end date | 11-25 |
| D44 | Built to run as an enterprise service: precomputed reads, policy-bounded source calls, batched today-first fan-out, per-tenant fairness (§10.4) | 11-25 |
| D45 | Menus are resolved when something changes and stored; reads are lookups; only dates after next week are computed per request (§5.7) | 11-25 |
| D46 | One response shape for one date or a range (up to 31 days), with per-day and per-daypart hashes and a schedule source marker (§12.4) | 11-25 |
| D47 | Each date in a range is resolved on its own, so a range can cross from a Core Menu week into a scheduled week | 11-25 |
| D48 | Offline retail devices get a weekly pattern with per-day items, hours per weekday and dated exceptions, versioned (§12.5) | 11-25 |
| D49 | Daypart hours are stored per weekday in the store's time zone | 11-25 |
| D50 | A daypart that runs past midnight belongs to the date it starts on | 11-25 |
| D51 | Each target has an attribute profile that trims what it receives (Proposed — confirm the profiles) | 11-25 |
| D52 | The AIMS push uses the `today_tomorrow` window: today's changes as they happen, tomorrow preloaded (Proposed — confirm) | 11-25 |
| D53 | Devices report the menu hash or package version they have; deliveries are recorded | 11-25 |
| D54 | Authentication per §13 (Proposed — confirm) | 11-25 |
| D55 | Service levels per §14 (Proposed — confirm) | 11-25 |
| D56 | Errors, paging, rate limits and `If-Match` edit safety per §12.6 | 11-25 |
| D57 | This document is shared as the build reference for people and AI agents; requirements in §16 trace to it | 11-25 |
| D58 | The product database, ETL and scheduling are specified in one connected document (`MENU_PLATFORM_DESIGN.md` in `menu-platform-spec`) because they share identities, events and data | 11-25 |
| D59 | No pretend menus: for dates Webtrition hasn't published, the UI says so and offers product search with usual days as a hint; the current cycle is never projected past its menu's end date (D78: expected days inside it) | 11-25 |
| D60 | Each station + daypart a Webtrition product is served at is a variant; station and daypart are always joined. Matching is by the variant. (Its "portion is not identity" part is superseded by D64) | 11-25 |
| D61 | Variants inherit the product's values and can override them at each level; a product edit applies to every variant that doesn't override that attribute. Price: D136 | 11-25 |
| D62 | Every Webtrition scheduled item names a variant. Logic picks it when it can (page daypart, single station, autofill rule); autofill choosing among several marks it for review | 11-25 |
| D63 | The same item can't be on a daypart page twice. (Its portion-choice part is superseded by D64) | 11-25 |
| D64 | Each portion is its own projection (`company, mrn, portion`), with its own station + daypart variants; portions of one MRN share a `family_key` for display only. Choosing a portion can settle the station | 11-25 |
| D65 | Other sources follow the same rule where possible: a POS item with size modifiers becomes one projection per size (`item\|modifier`), grouped by `family_key`. Done in ETL processing, not the UI | 11-25 |
| D66 | A scheduled item (called a placement before v2.7) is one variant on one daypart page on **one day**: adding on a day creates that day only, Every day creates seven. Day states are `auto`, `on` and `hidden` (autofill only); turning a day off deletes that day's item. Replaces the weekly row with `on_mask` / `off_mask` | 11-26 |
| D67 | The match to a source menu item is stored once per variant and date (`variant_day_links`), shared by every scheduled item with that variant that day; Core Menu items find it by their variant and the actual date. Replaces per-item `variant_day_links` | 11-26 |
| D68 | Products no longer on the menu, per store: archived at once per D69 (soft delete, edits kept, comes back when a template has it), or by hand; purged 90 days after archiving, or a year and a day if it has edits. Never archived while in use (D160). (Its rule for custom and retail products is replaced by D159; the timing by D167.) Supersedes D16 | 12-03 |
| D69 | Whether a Webtrition product is on the menu at a store is decided by the store's menu templates (menu list check, F1b) and what each template contains (`template_products`), not by days unseen. ~~A product in no active or upcoming template is archived at once; there's no Not on the menu step~~ (replaced by D167). Replaces the 28-day rule in v2.8 | 12-18 |
| D70 | A scheduled item follows a daypart's days: the page's when it serves the product, else the product's own (stored in `follows_meal_period_id`, or worked out when read for items without one). All pages adds to every page, as Every day adds to every day | 12-23 |
| D71 | A single serving location is never asked: one station in the daypart (the page's or the followed one) is chosen (`inferred`), from any daypart. Replaces "nothing is assumed" for items from another daypart (F8 rule 2) | 12-23 |
| D72 | Webtrition products' dayparts come from their schedule and aren't set in WAND. (Its other part, no daypart setting on custom products, is superseded by D128) | 12-23 |
| D73 | Which of a product's dayparts it follows on a page that doesn't serve it, when it has several: when added, the daypart picked in the pick list if it's the product's, else one with no page on the target (All Day), else the first in daypart order, stored as its follow. Items with no follow stored (pasted, copied, older) take the first in daypart order | 12-23 |
| D74 | The product list, the week build and validation are separate workflows | 12-24 |
| D75 | This week and next are cached and pre-built overnight, then validated on use, so a week is slow only once; until it's ready the UI says "Building your menu". Replaces "no nightly warm-up" in D29 | 12-24 |
| D76 | Webtrition is asked for one store and one day per call, because multi-day requests fail at some stores | 12-24 |
| D77 | An empty day never replaces saved data until a second live check agrees | 12-24 |
| D78 | Expected days: inside a menu's active range, dates not yet asked about are shown from the stored offered dates, labeled Expected | 12-24 |
| D79 | ~~WAND's cached route for the product list and week build; Compass direct for validation and new menus~~ Superseded by D89 | 12-24 |
| D80 | Admin keeps the site list; the ETL works only for sites switched on there. One site during the build stage | 12-24 |
| D81 | The platform moves to AWS before all Webtrition stores are switched on | 12-24 |
| D82 | The product database, ETL tables and site list live in Studio's project; Admin and Operator Hub reach them through its API | 12-24 |
| D83 | A new menu's items are loaded as soon as the menu is seen, ahead of other background work, reading direct from Compass | 12-24 |
| D84 | The menu list is always read direct from Compass, with every validation run, on opening a week and on Refresh now. Replaces the daily check in D69 | 12-24 |
| D85 | `OpHub_Playground` is the source of truth for how menu data is used, not for how it's fetched, cached or refreshed; this document is | 12-24 |
| D86 | The product retention policy (D68, D69) applies to everything the Webtrition workflows load; offered dates last one cycle, and expected days are never stored | 12-24 |
| D87 | The lab store is switched on first, then one real store | 12-24 |
| D88 | Archiving follows only the menu list and which menus are active or upcoming, never how long an item went unserved | 12-24 |
| D89 | Webtrition is read direct from Compass for everything, with the keys held as server secrets; WAND's combined route isn't used because it merges portions and hides missing days. Supersedes D79 | 12-24 |
| D90 | No assumed menu schedule: people create menus when they choose, and only each menu's own dates count | 12-24 |
| D91 | Items are matched by product (MRN + portion) and variant (station + daypart); the station and daypart are compared by name, because Webtrition's IDs change with every menu. Refines D60 | 12-24 |
| D92 | Product fields per §7.6 | 12-24 |
| D93 | Allergens shown are the Big 9 (US) or those plus Mustard and Sulphites (Canada), alphabetical, worked out from the stored source text | 12-24 |
| D94 | At-risk allergens are included in the allergen list shown, and recorded as at risk | 12-24 |
| D95 | "Ask Us" text is shown in full. The rest is superseded by D158 | 12-24 |
| D96 | Webtrition's allergen, nutrition, calorie and ingredient values can't be edited | 12-24 |
| D97 | When a variant appears more than once on a date, use the one with a price, then the most recently started menu, then the lowest sort order | 12-24 |
| D98 | Within one menu a station or daypart is recognized by its Webtrition ID, so a rename keeps schedules and local values; across menus it is recognized by any name it has had | 12-24 |
| D99 | Leave room for product photos and translations; build neither yet | 12-24 |
| D100 | Allergens are off on displays until approved for the store | 12-24 |
| D101 | Guiding principle: the system adapts to what people actually do and doesn't require them to follow the rules (§1) | 12-24 |
| D102 | Brands are part of the menu system. Studio owns them; a station points to at most one brand, and the brand belongs to the variant. A brand is always optional | 12-24 |
| D103 | A concept's brand rules are its approved list and stay strict; off-list station names are linked at the store or company. Suggestions need a person's OK | 12-24 |
| D104 | A label or signage zone can take suggestions from a brand or a station (D106). Items follow, labels take suggestions (D126) | 12-24 |
| D105 | A station renamed mid-menu keeps its brand | 12-24 |
| D106 | A brand or station only suggests items for a label. A person chooses what each label shows, during review; no label is filled automatically (signs: D125). Replaces the autofill part of D62 | 12-24 |
| D107 | Every item is a projection: importing from a catalog makes a WAND item, and labels, menus and signs read only WAND items | 12-24 |
| D108 | One standard attribute list. Different spellings of the same thing are one attribute; a source can't create one | 12-24 |
| D109 | WAND maps each source's fields to attributes in Admin, once per source type; a concept, company or store can change single lines | 12-24 |
| D110 | Items have templates. Custom items use the template of the items they share labels and menus with | 12-24 |
| D111 | One item can take one attribute from another source: that mapping is cancelled for the first source and added for the second, with no fallback. Safety attributes can't be moved | 12-24 |
| D112 | WAND makes templates for known patterns; people with concept-level access can edit them for their concept or add their own. Admin shows what customers have done. Concept-level access stands in for a permission until there is one | 12-24 |
| D113 | One inheritance rule everywhere: a value is inherited or locally applied, and a local one can always be reverted to inherited | 12-24 |
| D114 | Item templates allow several approaches: edit a WAND template or make a new one. An attribute shows only where a visual design uses it | 12-24 |
| D115 | A higher-level edit keeps values applied below it. The editor sees who has their own value and can choose to replace them. Replaces D4 | 12-24 |
| D116 | Two ways items are made, both ending in projections: imported from stores and owned by the company (Webtrition), or made at the concept and linked, never imported (retail) | 12-24 |
| D117 | A store's translation also becomes the company's when the company has none; it stays locally applied at the store that made it. Only translations move up | 12-24 |
| D118 | A concept controls its items: attributes are locked below it unless it opens them, and price comes from each store. No bulk import. Replaces D18 | 12-24 |
| D119 | The company's copy of a store's translation follows that store's corrections until someone edits it at the company | 12-24 |
| D120 | Physical place, menu, position on a menu, and category are four separate things (§6.4) | 12-24 |
| D121 | Placements and clusters are `location_groups` in code: physical places that organize devices (look and feel, content, hours) and show scheduled menus | 12-24 |
| D122 | Served at is the only place inside a store where an item's values differ: meal station + daypart for Webtrition and custom (D129), location group + daypart for retail. Nothing per device, menu or position. Long and short text are separate attributes. Widens D60 | 12-24 |
| D123 | People see "Serving area" for a location group, and "Served at" on items | 12-24 |
| D124 | A meal station is a category. It can infer the brand, menu and position; types and sub-categories can also decide the position | 12-24 |
| D125 | Categories and position rules are never required. Signs fill positions where rules exist; otherwise a person places items, or the menu is one mixed list. No rules means no helper logic. Replaces D7 | 12-24 |
| D126 | An item is scheduled once: Webtrition items in Webtrition, so they follow that schedule wherever they're placed; custom and retail items by placing them in WAND, so they follow nothing. On and Off still win. Extends D70 | 12-24 |
| D127 | The product shows everywhere it's used and can be removed from those places there; adding happens on the label or menu | 12-24 |
| D128 | Custom items are offered at every daypart and day unless narrowed. That decides where the item is listed and where an add starts, not its schedule. The station filter always starts on All; picking one hides custom items that don't name it (D132). (Where it's stored is changed by D129) | 12-24 |
| D129 | Served at is one row per meal station (section for custom items, D135), with its dayparts inside, for Webtrition and custom items alike. Each daypart can have its own days and values; blank uses the row's, then the item's. Stored as one variant per station or section and daypart. Webtrition's stations, dayparts and days are view only | 12-24 |
| D130 | A removed daypart or section keeps its values and gets them back when it's added again | 12-24 |
| D131 | Removing a daypart or section that's on labels or signs asks whether to remove it there too or keep it, using the next values up | 12-24 |
| D132 | Custom items can be at a section: they start at Any section, which can be changed to, or replaced by, one of the store's Webtrition stations or its own sections. This is how an item differs between an outdoor and an indoor menu | 12-24 |
| D133 | A custom item in another portion is another item, as with Webtrition, so custom Served at rows have no portion | 12-24 |
| D134 | The Served at list looks the same for Webtrition and custom items, and its rows don't expand. Changes are made only in Edit | 12-24 |
| D135 | For custom items a meal station is called a section (Any section, Add section). Webtrition items keep "Meal station"; the heading is Served at for both. Wording only, stored the same way | 12-24 |
| D136 | Price is editable at the top of an item only when it's the same everywhere it's served. When prices differ, the top shows the range and each is edited only at Served at | 12-24 |
| D137 | One Edit button for both kinds of item, opening at the picked station or section, and one Save for the whole page | 12-24 |
| D138 | Price follows normal inheritance: a company or concept price is used wherever no local price was applied, including where Webtrition's prices differ or are $0.00. A Webtrition price change should be made in Webtrition, and the company's edit screen says so | 12-24 |
| D139 | The site list is the stores' WAND integration settings, read live with an Enable beta button. Only switched stores are saved | 12-24 |
| D140 | Admin shows each site's request history (30 days) and switch changes (kept for good), and can send a test request that saves no items | 12-24 |
| D141 | The first build uses WAND's concept, company and store keys. No copies of `concepts`, `companies` or `stores` with their own IDs | 12-24 |
| D142 | The first build has no `product_links`: a Webtrition product is identified by recipe number and portion. Links come with retail items | 12-24 |
| D143 | The first build stores no resolved values per store until values can be edited, and has no job queue or date partitions while one store is on | 12-24 |
| D144 | The first load is started by a person in Admin and shows its progress, one day at a time. It becomes automatic with the overnight build | 12-24 |
| D145 | Ask Compass for up to 10,000 items a day; its own limit is 1,000 | 12-24 |
| D146 | A combo's parts are kept separately, and the combo's price is never a part's price. The combo itself is an item (D149) | 12-24 |
| D147 | Checks during the day use the light response; full detail only for new or changed items, read by station. Existing recipes get full detail overnight | 12-25 |
| D148 | First build: updates run 5 AM to 10 PM in the time zone on WAND's store record. A store with no time zone, or an unknown one, isn't updated by itself; it's never guessed | 12-25 |
| D149 | One model for combos and options: an item has groups of parts, either all included or a choice | 12-25 |
| D150 | Price order: local edit, price sent for the whole item, then a price rule. Nothing is added up unless someone chose it, and a missing price is never guessed | 12-25 |
| D151 | A Webtrition combo is matched by its name and its parts | 12-25 |
| D152 | An option leaves, adds to, subtracts from or replaces the price, and separately the calories. Sizes stay separate items unless a concept keeps them as options | 12-25 |
| D153 | A combo's calories, nutrition and allergens come from its parts; one unknown part makes the total unknown. An option's allergens stay with the option | 12-25 |
| D154 | Each group carries cues for the design: what it is, and where it belongs. The design decides how to use them | 12-25 |
| D155 | Each option is turned on or off for the menu. Options from a POS start off | 12-25 |
| D156 | An option is an item of its own kind, so prices per store, translations, out of stock and source links work without anything new. It can't be scheduled | 12-25 |
| D157 | A company or store can turn options on and off for itself, as a local change that can be reverted. The owner can lock a group | 12-25 |
| D158 | No allergen text means no allergens, unless the item has no ingredients either: then it's unknown. Replaces part of D95 | 12-25 |
| D159 | A custom product made in Operator Hub is usable at once and goes to Studio for approval. Not approved and not in use for 7 days: archived, then deleted after 30 more. Approved products, and those made in Studio, stay until someone removes them. Replaces the custom and retail part of D68 | 12-25 |
| D160 | In use = on a retail label, a sign, the Core Menu, or scheduled today or later. A product in use is never archived by itself | 12-25 |
| D161 | The 7 days start again when a product stops being in use, when the request is sent again, and with Keep longer | 12-25 |
| D162 | Approval picks the stores: the one that made it, chosen ones, or all. Custom names are unique per store, not per company | 12-25 |
| D163 | Studio can archive a product that's in use, after seeing where, now or after today. Stores can't | 12-25 |
| D164 | Every product shows when it was last used, so unused ones can be cleaned up. A Webtrition product whose menu ended can only be kept by using it or by Keep longer | 12-25 |
| D165 | A duplicate can be replaced by an existing product, which takes its places on labels and schedules | 12-25 |
| D166 | Values typed when an item is made belong to the item, so later edits in Studio reach the store that made it | 12-25 |
| D167 | One clock for custom and Webtrition products: 7 days of Archiving soon, archived, deleted 30 days later. Webtrition products with edits are kept 366 days, so a seasonal menu can bring them back. Replaces the timing in D68 and D69 | 12-25 |
| D168 | The base week is called the **Core Menu** on every screen and in the docs, not the Default Week. Code, API paths and stored values keep `default` | 12-26 |

## 19. Open items and proposed decisions

Nothing blocks approval of the design. These **Proposed — confirm** items need the owner's decision;
build to the proposal until they're confirmed or changed.

| # | Decision needed | Proposal | Where |
|---|---|---|---|
| P1 | How people sign in | WAND sign-in (existing Cognito user pool), JWT with role and scope | §13.1 |
| P2 | How devices authenticate | Per-device token at registration, hashed, scoped to store and targets, revocable, rotated yearly | §13.1 |
| P3 | How partners authenticate | OAuth 2 client credentials per company with scopes | §13.1 |
| P4 | Roles | Brand manager, company admin, store manager, viewer | §13.2 |
| P5 | Speed and availability targets | As in §14.1 | §14.1 |
| P6 | Rate limits | Device 60/min, partner 600/min, UI user 300/min | §12.6 |
| P7 | Attribute profiles | `label_2in`: name, price, icons; `label_3in`: + calories; `signage`: name, description, price, calories, allergens, icons, nutrition summary | §9, §12.4 |
| P8 | AIMS push window | `today_tomorrow` | §9, D52 |
| P9 | Offline package horizon | 8 weeks of exceptions | F14 |
| P10 | Wait before an uncached request falls back | ~5 s | F2b |
| P11 | Each source's real limits for its first policy | Confirm PAR's daily sync time and other POS rates in phase 2 | §5.2 |
| P12 | How long archived products are kept | 30 days; 366 days (a year and a day) for Webtrition products with edits, so an annual or seasonal menu can recall them | §10.5, D167 |
| P13 | Should labels using a brand or station ever fill automatically, and by what rules (which items deserve a label, which label gets which)? | Open, being thought through. Until then a person chooses (D106) | §4.10 |
| P14 | How long Archiving soon lasts | 7 days for custom and Webtrition alike; Keep longer starts them again | §10.5, §10.6 |

## Change log

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-11-25 | Restructured as the reference for approval: infrastructure choices, full schema, flows F1–F11, APIs, build plan |
| 2.16 | 2026-12-24 | Served at is one row per meal station, or section for custom items, with its dayparts inside, and custom items can be at sections (§6.4, §15.3, §15.6). Price is edited at the top only when it's common; one Edit and one Save. `products.all_dayparts` and `product_variants.offered_days` replace `offered_dayparts` and `offered_days`; `product_variants.station_id` can be null; `product_values.station_id` and `any_section`; D129–D137; R-UI-15–19 |
| 2.17 | 2026-12-24 | A company or concept price follows normal inheritance, and Webtrition prices should be changed in Webtrition (§6.3, D138); R-UI-20 |
| 2.18 | 2026-12-24 | The site list is WAND's integration settings read live, with request history and a test request (§5.8, §8, §12.2, D139, D140); `etl_site_changes`, `etl_runs`; `etl_sites.synced_at` removed; R-ETL-18 |
| 2.19 | 2026-12-24 | What the first import build does differently (§17, D141–D144), and what a real 28 days showed: more than 1,000 items in a day, stalls, and combos (§5.8, §6.1, D145, D146); R-ETL-19, R-ETL-20 |
| 2.20 | 2026-12-25 | How daily checks find new items without reading everything in full (§5.8, D147), and when the first build updates a store (§17, D148); R-ETL-21 |
| 2.21 | 2026-12-25 | Combos and options (new §7.10): parts in groups, price rules, calories and allergens from the parts, and cues for designs (§6.1, §7.2, F3, F6, §12.4); `part_groups`, `part_group_items`, `option_shown`, `product_part_groups`, `product_price_rules`, `products.combo_key`, kind `option`; D149–D157; P14 closed; R-ETL-22, R-PD-30–36 |
| 2.22 | 2026-12-25 | No allergen text means none, not unknown (§7.7, §7.10, D158); R-PD-12, R-PD-32; combos in the first import build (§17) |
| 2.23 | 2026-12-25 | Approval and archiving of custom products (new §10.6, §15.8): usable at once, reviewed in Studio; approved and Studio-made products stay until removed. One clock for custom and Webtrition: 7 days of Archiving soon, archived, deleted 30 days later, or 366 for Webtrition products with edits (§10.5, §15.7). Keep longer and Last used. `products.review`, `all_stores`, `made_at_store`, `location_products.archive_on`; D159–D167; R-PD-5, R-PD-9, R-PD-37–44, R-UI-11, R-UI-21; P12, P14 |
| 2.24 | 2026-12-25 | The first import build now follows D167: 7 days of Archiving soon, deleted 30 days after archiving. What it still leaves out is listed (§17) |
| 2.25 | 2026-12-26 | The Default Week is now called the Core Menu (D168). Only the name changes |
| 2.15 | 2026-12-24 | Two ways items are made (new §7.9): imported from stores with translations shared through the company, or made at the concept and only linked. Bulk POS import removed (F3, F4, `concept_source_rules`, `create_mode` `seed`); `editable_below`, `product_values.origins`; D18 superseded. Location groups, menus, positions and categories kept apart, Served at for every kind of item (new §6.4: `location_groups`, `menus`, `menu_positions`, `menu_position_rules`, `location_group_menus`), label description; categories never required (D7 superseded); items follow a schedule only when another system made it, and the product shows and can remove where it's used (§4.9); custom items have editable dayparts and days, all by default (§15.3, `offered_dayparts`, `offered_days`; part of D72 superseded); D116–D128; R-PD-23–29, R-SCH-17–18 |
| 2.14 | 2026-12-24 | Guiding principle in §1; brands from Studio (new §6.2, `store_place_brands`); labels and zones can follow a brand or station, which suggests items for a person to choose (new §4.10); `items[].brand` in the menu response; attributes, item templates, source maps and per-item source changes (new §7.8, F6 value order); one inheritance rule, and higher-level edits keep local values (new §6.3, D4 superseded); D101–D115, P13; R-PD-14–22, R-SCH-15–16 |
| 2.13 | 2026-12-24 | Matching across menus by product and variant, with stations and dayparts compared by name (new §6.1: `menu_places`, `menu_place_names`, `source_place_ids`); Compass direct for everything; no assumed menu schedule; product fields (§7.6) and allergens (§7.7, `store_allergen_rules`); D89–D100; R-PD-10–13 |
| 2.12 | 2026-12-24 | Webtrition workflows and the site list (new §5.8): product list, week build and validation are separate; overnight pre-build; one day per call; empty days checked twice; expected days; routes; one site at a time from Admin; AWS before all sites. `variant_offered_days`, `etl_sites`; `GET /sites`, `PUT /sites`; F1, F2, F2b, F5, F11; menu list check direct from Compass; D74–D88; retention for the new data; R-ETL-11–17 |
| 2.11 | 2026-12-23 | Dayparts: a scheduled item follows a daypart's days (new §4.9); All pages adds to every page; a single serving location is never asked; a daypart isn't a product attribute, custom and retail products are offered at every daypart. F8 rule 2, §15.3; D70–D73; R-UI-12 |
| 2.10 | 2026-12-18 | Variants are shown to staff as **Served at** ("Grill · Lunch"); "variant" is the data term only (glossary, §15.6). Avoid "serving" (serving size) |
| 2.9 | 2026-12-18 | Merged v2.7 (made on one machine) and v2.8 (made on another); v2.8's D67 renumbered D68. Products are archived as soon as the daily menu templates check finds no active or upcoming template containing them (no 28-day timer, no Not on the menu step): `template_products`, `source_cycles.ended_at`, F1 / F1b steps, §10.5. Archived products are purged after 90 days, or 366 days if they have edits (`customized`, `purge_after`). §15.7 reworked. D69; R-PD-5, R-PD-9, R-UI-11 changed; P12 |
| 2.8 | 2026-12-03 | Products no longer on the menu: per-store `location_products.status` (`active` / `off_menu` / `archived`), 28 / 90 / 366-day policy (custom and retail: 90 days unused, `last_used`), Archive now and Restore, purge (new §10.5, §15.7, archive / restore API); `products.status` `inactive` → `archived`; D68 (numbered D67 on GitHub) supersedes D16; R-PD-5 changed; R-PD-9, R-UI-11 |
| 2.7 | 2026-11-26 | Scheduled items are per day: one variant on one daypart page on one day; adding on a day creates that day only, Every day creates seven; day states `auto` / `on` / `hidden`, turning a day off deletes it (§4.8). The menu item match is stored once per variant and date (`variant_day_links`), replacing `menu_item_links`. Placement renamed scheduled item (`menu_week_items` → `scheduled_items`). I12, §4, §6, §9, §10, F2, F5–F8, F11, F14, §12.3, §15.3; D66, D67 (D33 superseded); R-SCH-2, R-SCH-14, R-UI-10 |
| 2.6 | 2026-11-25 | Portions are unique projections again (`company, mrn, portion`), each with its own station + daypart variants; `family_key` groups sizes. POS size modifiers become one projection per size in ETL processing (F3). Placement `portion` and variant `portions` removed. D64, D65; D60 and D63 partly superseded; R-ETL-10 |
| 2.5 | 2026-11-25 | Open item P12 settled as D63: two portions at one station and daypart force a portion choice (placement `portion`, part of the match); a portion can settle the station; no duplicate items on a daypart page (unique indexes, `409`). R-SCH-13 |
| 2.4 | 2026-11-25 | Portion no longer makes an item unique: a Webtrition product is the recipe (MRN) and each station + daypart is a variant (`product_variants`) that inherits and can override the recipe. Matching is by MRN + station + daypart. Placements name a variant, chosen by logic where possible (F8, `variant_choice`); `moved_to` hint; recipe/variant product cards (§15.6). D1–D2 superseded; D60–D62; R-PD-8, R-SCH-12, R-UI-9 |
| 2.3 | 2026-11-25 | Dates Webtrition hasn't published: no predicted menu, "not published yet", search only, `not_published` day status (§4.3, F5, F8, §15); R-SCH-11, R-UI-8; D59 |
| 2.2 | 2026-11-25 | Moved to its own public repo, `ericmelgaard/menu-platform-spec`; build repos point to it; UI style guide reference names the Operator Hub repo |
| 2.1 | 2026-11-25 | Renamed to Menu Platform Design (file `docs/MENU_PLATFORM_DESIGN.md`); scope names all three systems; goals per system (§1.1–1.3); product database scope boundary; system map and questions in "Using this document"; D58 |
| 2.0 | 2026-11-25 | Shareable build reference: "Using this document" with agent instructions; §5.7 compute on change; §12.4 response format and ranges; §12.5 offline package; §12.6 errors, paging, rate limits, edit safety; §13 security and access; §14 service levels and monitoring; §15 UI representation; §16 numbered requirements; daypart hours, attribute profiles, offline and device tables; F14, F15; build phases 7–8; D45–D57; §19 proposed decisions |
| 1.5 | 2026-11-25 | Default Week by reference (§4.7, F5, F7, F13); recurring end date; §10.4 scale as an enterprise service; D42–D44 |
| 1.4 | 2026-11-25 | §4.6 how a mixed weekly menu is stored; §5.6 what refreshes on view and API by date; `shown_menus` for past days; `GET /menus` for any date (F13); why not Airflow; link priority example; D37–D41 |
| 1.3 | 2026-11-25 | New §4 Life of a menu item (validation response first, placements vs menu item links, link states, example); new §10 Data retention and volume; `menu_item_links`; slim dated rows; F5, F6, F8 rewritten; D32–D36 |
| 1.2 | 2026-11-25 | Seeding only at setup and on a new active menu template (F1b); no nightly warm-up; on-demand projection update (F9b); D29–D31 |
| 1.1 | 2026-11-25 | Added §5 freshness and sync strategy: request kinds, sync policies, validation states, scheduler / queue / single-flight patterns, change delivery. Day-level cache, sync tables, change feed and subscriptions; flows F2, F2b, F12; D24–D28 |
