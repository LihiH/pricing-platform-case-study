# Pricing Platform: Case Study

**An internal web app that automates how a cross-border e-commerce company builds shipping price lists for its customers. Work that was done by hand in Excel and SQL now takes minutes, with far fewer mistakes.**

The company provides international shipping to online retailers, and each retailer gets its own price list. Building these by hand was slow, and a pricing mistake could cost the company or its customers money.

*On this page, a "merchant" is an online retailer (the company's customer), and a "rate card" is its shipping price list.*

> 📌 **About this repository:** this is a *case study*, not the product. The application was built for internal use and runs on confidential company systems and data, so **no source code, schemas or confidential data are published here.** The video was recorded with a test merchant, and confidential values are hidden. The diagrams and code snippets are simplified illustrations I wrote for this page.

| | |
|---|---|
| **Role** | Solo developer: discovery, design, backend, frontend, data, deployment, support |
| **Timeline** | July 2026 – December 2026 |
| **Users** | 8 people, including managers, across 2 teams |
| **Headline result** | Complex merchant rate cards cut from **~60 to ~3 minutes** and simple ones from **~10 to ~1**, with about **30 generated every week**. Cost analysis cut from **~60 to ~5 minutes**, which saves an estimated **~65 hours a month**. The annual carrier price increase went from **~3 weeks to ~3 days** |
| **Stack** | Python · Flask · React 18 · SQL Server · Snowflake · pandas · xlsxwriter / openpyxl · Server-Sent Events |
| **Built with** | Claude Code (AI-assisted development) |


https://github.com/user-attachments/assets/2fbc021c-9c22-41e2-8471-d76bee89d3c4


---

## The Problem

The pricing team manages shipping rates for many merchants across many carriers, countries and weight tiers. Before this tool, almost every pricing task was done by hand:

- **Rate cards always needed manual work.** The company portal could export rate cards, but the output always needed manual adjustments. Anything non-standard meant pulling data from the database by hand and rebuilding it in Excel: weight units, currency formats, country filters. It was slow, repetitive and easy to get wrong.
- **Carrier comparisons were done by eye.** Finding the cheapest carrier for each route and weight meant cross-referencing several rate sheets, some with gaps.
- **Cost analysis was slow and rigid.** A BI dashboard and an earlier standalone script existed, but answering a specific markup or savings question took much longer. The script also offered few configuration options: no way to change the time period, weight source or surcharges.
- **Configuration history was opaque.** Shipping configurations are copied between templates and across environments. Finding where one *originally* came from meant following the chain manually.
- **Nothing scaled.** Every task was per-merchant, so a 20-merchant request meant doing the same work 20 times.

## The Solution

A local single-page web app that brings these workflows into one interface. Each module replaces a manual process:

| Area | Module | Replaces |
|---|---|---|
| **Generate** | **Rate Card Generator**: formatted Excel workbooks with correct weight units, currency formatting and country/weight filtering | Manual adjustments to portal exports, and database pulls plus Excel for anything custom |
| | **Carrier Comparison Cards**: color-coded workbooks showing the cheapest carrier per route and weight | Manual cross-carrier comparison |
| | **Carrier Rate Card Generator**: a standalone tool for the annual carrier price increase | A weeks-long manual year-end process |
| **Analyze** | **Merchant Cost Analysis**: markup or savings analysis with a configurable time period, weight source and surcharges | A slow BI workflow and a limited, hard-to-configure script |
| | **Order Explorer**: order investigation in an interactive table, with column selection, filtering, sorting and pagination over warehouse data | BI dashboards and scripts, followed by manual adjustments and calculations |
| **Trace & Manage** | **Configuration Lineage Tracing**: resolves the full copy chain of a shipping configuration across environments back to its source | Manual multi-database lookups |
| | **Merchant Management**: screens for managing special-handling merchant lists | Shared spreadsheets |
| **Shipping Method Operations** | **Upload File Builder**: builds rate upload files that adjust existing rates, such as adding a surcharge. The adjustment can be per parcel or per kg, a percentage or a fixed amount, for all routes or only selected ones, depending on the business case | Building each upload file by hand |
| | **Rate Comparison**: compares two shipping methods, or a merchant's full rate card against a proposition rate card, including between two environments | Manual rate comparison |
| | **Rate Viewer**: shows the rates of any shipping method, with a quick environment switch and filters | Manual rate lookups |
| **Scale** | **Bulk Operations**: runs any of the above for many merchants at once, with live progress | Repeating each task N times |

### From scattered scripts to one platform

The platform didn't start from zero. Over time I had written **standalone Python scripts** for individual pricing tasks, such as generating surcharge upload files. Each script worked, but they were scattered and had to be run by hand. Each also had its own inputs and very few configuration options.

Pricing Platform **brought those scripts together into one product**. It gave them shared data access to the operational database and the warehouse, a UI that non-developers can use, many more configuration options, and a bulk mode that runs any task across many merchants. New capabilities such as configuration tracing, the order explorer and live bulk progress were built on the same foundation.

### Architecture

```mermaid
flowchart LR
    U[User's browser<br/>React 18 SPA] -- REST + SSE --> F[Flask API<br/>localhost]
    F -- live configuration --> SQL[(Operational DB<br/>SQL Server)]
    F -- historical shipments --> SF[(Data warehouse<br/>Snowflake)]
    F -- pandas --> X[Excel engine<br/>xlsxwriter / openpyxl]
    X -- .xlsx download --> U
    L[One-click launcher] -. installs deps, starts server,<br/>opens browser .-> F
    OD[Shared cloud folder] -. distributes build .-> L
```

---

## Impact

| Workflow | Before | After |
|---|---|---|
| Merchant rate card (simple) | ~10 min | ~1 min |
| Merchant rate card (complex) | ~60 min | ~3 min |
| Merchant cost analysis | ~60 min | ~5 min |
| Single carrier rate card | ~4 hours | ~5 min |
| Annual carrier price increase | **~3 weeks** | **~3 days** |

- **Usage:** about **70 cost analyses a month** and **30 rate cards a week**. The team also uses it constantly for day-to-day lookups of merchants, configurations, rates and routes.
- **Time saved:** cost analysis alone saves an estimated **~65 hours a month** (~55 minutes × ~70 runs).
- **Scale:** bulk runs usually cover **5 merchants** at once and have handled **20+**, where each would otherwise be a separate manual job.
- **Adoption:** **8 users across 2 teams**, including managers.
- **Quality:**
  - **Far fewer pricing mistakes.** Calculations and checks that were done by hand are now built into the tool.
  - **Missing prices are flagged before anything reaches a customer.** If a customer-facing rate card has gaps (for example, one built for a single shipping method instead of the full set), the tool warns the user to fix them before sending.
  - **Multi-hub merchants are priced correctly.** For merchants that ship from several hubs, the tool optimizes rates per shipping origin, instead of applying one origin's rates to every route.
  - **Manual formatting errors are gone,** such as wrong weight units, broken currency formats and missed countries.

---

## Technical Highlights

### 1. Carrier comparison algorithm
**Challenge:** Carriers publish rates at different weight tiers, so a direct cell-by-cell comparison has gaps, and a gap must not count as "free."
**Approach:** Line each carrier's rates up on a shared route × weight grid. **Backward-fill** missing tiers from the next defined tier, then take a group-wise **minimum** across carriers to find the cheapest per cell, and record *which* carrier won. The Excel layer then colors each cell by the winning carrier, so the workbook can be read at a glance.

```python
# Simplified illustration (not production code)
grid = rates.pivot_table(index=["carrier", "route"], columns="weight", values="rate")
grid = grid.bfill(axis=1)                       # fill gaps from the next weight tier
long = grid.stack().rename("rate").reset_index()
best = long.loc[long.groupby(["route", "weight"])["rate"].idxmin()]
# best = cheapest rate + winning carrier per cell -> drives cell colors
```

### 2. A multi-stage CTE pipeline for cost analysis
**Challenge:** Cost analysis needs revenue, carrier cost, invoiced cost and duty/tax fees for the same parcels. Each comes from a different slice of the same large shipment tables.
**Approach:** One warehouse query built as a **10-stage pipeline of CTEs**, where each stage has a single job:

```mermaid
flowchart LR
    A[Parameters] --> B[Active routes] --> C[Revenue parcels] --> D[Cost base scan]
    D --> E[Invoiced subset]
    D --> F[Duty/tax fees]
    E --> G[Method details]
    F --> G
    G --> H[Raw dataset] --> I[Pivot] --> J[Final output]
```

The key decision was **one base scan, several views of it**. The base stage reads the rows once. One downstream stage filters to invoiced parcels for cost, and another reads the full set for duty/tax fees, which the invoice filter would otherwise drop. This keeps the logic auditable stage by stage and avoids repeated full-table scans.

### 3. Reconciling two incomplete sources of truth
**Challenge:** A key shipping-method classification had no single reliable source. The operational database was more accurate but depended on free-text descriptions. The warehouse had a structured flag that covered older records the description check missed.
**Approach:** Use the operational check as the primary source and the warehouse flag as the fallback. **Neither source is complete on its own**, and I found that by checking both against real cases instead of trusting the schema.

### 4. Real-time progress for long bulk jobs
Bulk operations can run for minutes across many merchants. Instead of a frozen spinner, the Flask backend streams per-merchant progress to the React UI over **Server-Sent Events**, so users can see what is processing, what succeeded and what failed while the job runs. SSE fit better than WebSockets here: the traffic only goes one way, it runs over plain HTTP and it needs no extra infrastructure.

### 5. Distribution without a server: a cloud-sync-friendly build
**Constraint:** No internal hosting was available. The app had to reach non-technical users' machines through a shared, synced cloud folder.
**Problem:** Sync clients try to sync everything, and a React project has around 200 MB of `node_modules` plus content-hashed bundle names that change on every build, so each build would cause sync churn and conflicts.
**Approach:** React builds in a **temp directory outside the synced folder**. Then a `postbuild` script **renames hashed bundles to stable file names** and copies only the output across. A release now syncs **3 small files**.

### 6. Zero-config launcher for non-developers
Users double-click one file. The launcher **finds Python, installs any missing packages, starts the server, polls a health endpoint until it is ready, and opens the browser**. First-time setup and everyday use are the same step, which matters a lot when the users are analysts and not engineers.

### 7. Small details
- **Non-ASCII in HTTP headers:** custom response metadata containing accented characters crashed the UI, because HTTP headers are effectively ASCII/Latin-1. I added an ASCII-safe encoding layer for all custom headers.
- **Theming:** 5 dark/light themes built on CSS custom properties, so adding a theme is a variables block and needs no component changes.
- **And one for fun:** a hidden mini-game easter egg for users who find it. 🟡

---

## My Role

I was the **only developer** on this project, end to end:

- **Evolution:** started with standalone Python scripts for individual tasks, then designed and built the platform that replaced them
- **Discovery:** worked with the pricing team to map their manual workflows and pick the highest-value ones to automate first
- **Design:** UX for non-technical users, module structure and data-source strategy
- **Backend & data:** Flask API, operational and warehouse queries, pandas transformations, Excel generation
- **Frontend:** React 18 SPA, interactive data explorer, streaming progress UI, theming
- **Delivery & support:** build pipeline, launcher, rollout, user feedback and ongoing iteration

## What I'd Do Next / Lessons Learned

<!-- ✏️ Keep the points that are true for you. -->

- **Hosted deployment:** moving from a synced folder plus a local launcher to an internal hosted service would remove per-machine setup and centralize updates and logging.
- **Automated tests around the money logic:** carrier comparison and markup calculations are the highest-risk code and the best candidates for regression tests against known-good outputs.
- **Query layer:** moving the long CTE pipeline into a versioned, tested query module (or dbt models) would make changes safer.
- **Lesson:** the hardest problems were about **data truth**, not code. Which source is authoritative? Why do two systems disagree? Solving those problems is what made the tool trustworthy.

---

*Questions about this project are welcome. I'm happy to go deeper in an interview.*
