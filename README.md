# georgeyabesh.com.au

Personal site of George Yabesh, with a password-protected Mining Tools workspace. Hosted free on GitHub Pages from this repository, with the custom domain set in `CNAME` (DNS at VentraIP).

> Keep this repository free of passwords and client data. It is public.

## What is in this repository

| File | What it is |
|---|---|
| `index.html` | The public site: profile, experience, projects, Mining Tools teaser, contact |
| `tools.html` | The Mining Tools workspace. All tool code is **encrypted** inside this file (AES-256-GCM, key from the password with PBKDF2-SHA-256, 600,000 iterations) and is decrypted in the browser after the password is entered |
| `George-Yabesh-Resume.pdf` | Two-page resume linked from the site |
| `og-image.png` | Preview image for links shared on LinkedIn, Teams and similar |
| `robots.txt`, `sitemap.xml` | Search engine files. `tools.html` is marked `noindex` and left out of the sitemap |
| `CNAME` | Custom domain for GitHub Pages |
| `README.md` | This file |

Visitor analytics: GoatCounter (account `georgeyabesh`). Resume downloads are logged as the event `resume-download`.

## Updating the site

1. Get the updated files (a zip from Claude, or your own edits).
2. On GitHub, open this repository, choose **Add file → Upload files**, drag in every file, then **Commit changes**.
3. GitHub Pages republishes within about a minute. Hard-refresh the page (or open it in a private window) to see the change.

## Mining Tools workspace (`tools.html`)

One password opens five tabs (the fifth is Training, an animated step-by-step course through the suite):

| Tab | Purpose |
|---|---|
| **OreLogic** | The costing tool: brief to boardroom, with its own Mine design, first-principles fleet and crews (the former Fleet Costs), NPV summary, business lens, versioned projects and consulting quotes (guide below). Also published on its own as a standalone app |
| **MineCAD 3D** | Stand-alone 3D CAD for quick day-to-day analysis: shaded triangulations, strings, block models, probe and measure, interrogator and long-term schedule (guide below) |
| **BlastBench** | Open-pit drill and blast pattern design, loading, tie-ups, printable maps and a **3D view** of every hole |
| **Mine Scheduling** | Weekly (two-week) production planner built on the Parker Range Planning Template v2: same input columns (paste from the CSV or Excel sheets), same 18-page weekly report (guide below) |

Things to know:

- **The site holds a snapshot.** A tool change means rebuilding `tools.html` and uploading it again.
- **Data stays in your browser.** Saved projects and plans live in that browser's storage on that device. Nothing is uploaded anywhere. Export files to back up or to move between devices.
- **The password is not written here.** The repository is public. Choose a longer passphrase if the tools ever hold anything sensitive; the encrypted file can be attacked offline if the password is guessable.

---

## OreLogic estimator: user guide

### The workflow

OreLogic v4 is one costing tool, from the brief to the boardroom. Fleet Costs is now part of it (Fleet & people), and it has its own Mine design, so nothing is imported from another tool. Each page has **Back** and **Next** buttons. The left menu marks each step done (✓), worth improving (●) or not started (○).

**Workspace**

| Page | What you do there |
|---|---|
| **Projects** | All your estimates. Filter **Active / Archived / All**, search by name, client, site or commodity, sort by recent, client or name. Each card shows commodity, perspective, revision and last NPV, with **Open, Versions, Duplicate, Archive, Export, Delete** |
| **Quotes** | Consulting quotes (see below) |
| **Process library** | The full value chain and step descriptions for each commodity. The iron ore flow follows the Rio Tinto Pilbara process diagram |
| **Quick estimators** | Factored estimate (capacity scaling, cost index, exchange), AusIMM study class guide and rules of thumb for checking an estimate |

**Build the estimate**

| Step | Page | What you do there |
|---|---|---|
| 1 | **Brief** | Client, site, prepared and reviewed by, revision, study class, currency. **The decision**, objectives, stakeholders and **approach** (predictability–malleability matrix). Perspective: **Mine operator** or **Contractor** |
| 2 | **Scope** | Click process steps in or out; presets for whole of project, feasibility, operations only, mining contract, drill and blast only and others |
| 3 | **Mine design** | The project's own CAD space (see below). Becomes the recommended path when mining or drill and blast is in scope. Every schedule run updates the estimate |
| 4 | **Volumes** | Where the volumes come from: **Mine design**, **Generate from totals** or **Enter or paste by year**; the year table, densities, plant capacity and stockpiling |
| 5 | **Fleet & people** | Choose **Unit rates (simple)** or **Fleet and crew build-up (first principles)** (see below) |
| 6 | **Cost build-up** | One step at a time: costing model, calculator inputs, cost lines. Lines made by the fleet build-up are shown with ⚙ and the library lines they replace are greyed out |
| 7 | **Revenue & finance** | Price, FX, royalty, recovery and payability; discount rate, tax, escalation, working capital; WACC (CAPM) helper; cut-off grades |

**Results & decisions**

| Step | Page | What you do there |
|---|---|---|
| 8 | **Results & NPV** | KPIs, **NPV summary**, annual cash flow, value bridge, spend by phase, unit costs, cash flow table, model checks |
| 9 | **Business lens** | Contribution and break-even (CVP), EVA and returns, ESG and carbon |
| 10 | **Risk & scenarios** | Tornado, spider plot, two-way grid, break-even changes, Monte Carlo, saved scenarios |
| 11 | **Decisions** | Decision tree with value of information; bid strategy in contractor view |
| 12 | **Strategy** | Five Forces, VRIO, Three Horizons, implementation (Kotter) and balanced scorecard |
| 13 | **Report** | A4 PDF with the executive lens, NPV summary, discounted cash flow and fleet build-up, plus the cash flow CSV and the project file |

**Operate**

| Page | What you do there |
|---|---|
| **Plan vs actual** | Enter actual quantities and costs for a year. A flexible budget separates the **activity variance** (more or less work done) from the **spending and efficiency variance** (price and productivity) for every step |

### Mine design (OreLogic's own CAD)

**Mine design** is part of each project; each project keeps its own design files in the browser, and they are copied when you duplicate a project.

1. **Data**: load topography, pit or stage shells, ramp strings and a block model (Surpac .str/.dtm, DXF, OBJ, CSV). No files? Use **Manual volumes** or the demo pit.
2. **Model** and **Inventory**: stages, benches and materials; bench volumes, tonnes and grades. The interrogator reports any block model by attribute.
3. **Schedule**: the ramp-led long-term schedule, with drill and blast if wanted. **Each run updates the estimate automatically.**

The estimate then takes, year by year:

- ore tonnes, grade and waste volumes;
- drill metres, holes, explosives and blasted BCM, replacing the pattern-based quantities (the drill and blast step is switched on);
- average mining depth, which sets the haul distance (surface haul + depth ÷ ramp gradient) in both the load and haul calculator and the fleet build-up.

If the design grade is far from typical for the commodity (for example per cent iron used on a gold project), OreLogic warns you to check the grade attribute.

### Fleet & people (first principles, formerly Fleet Costs)

Switch on **Fleet and crew build-up** to replace the machine and operator lines in Load & haul, Drill & blast and Ancillary with a first-principles build-up:

- **Fleet class** presets (55 t, 90 t, 136 t or 220 t trucks with matching loaders and drills), then edit every unit: price, life, fuel, lube, parts, overhaul, tyres, GET, availability, use, trade hours, salvage, lease term or dry hire.
- **Productivity**: bucket, fill, swell and passes; truck spot, dump and wait; flat and ramp speeds loaded and empty; effective minutes, presentation and queue factors; year-1 ramp-up.
- **Haul profile**: flat haul to ROM and dumps plus a ramp that follows the Mine design pit depth (or a deepening per year).
- **Whole units by year**, with **purchase and replacement** capital (depreciated) or **leasing**.
- **Crews**: operators per unit per shift times shifts and roster cover; trades from machine hours; fixed supervision; FIFO flights and camp for crews.
- **Diesel litres** from machine hours feed the Scope 1 emissions in the Business lens.

### Projects, versions and recovery

- **Versions** (top bar, or on a project card) saves a frozen copy of the whole estimate with a label (for example "Issued to client" or "PFS gate"). Tick **Next revision** to step the revision letter (A → B).
- **Restore** a version (the current state is saved first), **Open as copy**, **Download** or delete it.
- **Archive** old projects to clear the list without losing them; restore them from the **Archived** filter.
- **Delete** keeps a copy under **Recently deleted**, so a project can be brought back.
- Projects and versions live in this browser. Use **Back up all projects** or **Export** for a copy elsewhere.

### NPV summary

On **Results & NPV** and in the report:

- post-tax and pre-tax NPV at 0, 5, 8, 10, 12, 15 and 20% and at the model rate, with the profitability index (1 + NPV ÷ PV of capital) and a chart;
- IRR post-tax and pre-tax, MIRR, payback and discounted payback, PV of capital;
- the **discounted cash flow** by year: free cash flow before and after tax, discount factor, present value and cumulative present value.

All use the same timing as the model (end-of-year or mid-year discounting, real dollars).

### Sensitivity the AGSM way, and hover notes

- **Sensitivity analysis** (Risk & scenarios): each input moves on its own to its pessimistic and optimistic value, with everything else at base, and NPV is recalculated (AGSM Corporate Finance). Defaults start from the AusIMM accuracy for the study class; change any value.
- **Scenario analysis**: pessimistic, base and optimistic cases with probabilities give the expected NPV, standard deviation, coefficient of variation and the chance of a loss.
- **Hover notes**: hover any underlined title, measure, menu step or costing model for a short summary and its source (AGSM, AusIMM Cost Estimation Handbook, ATO).
- **AusIMM reference values**: study-class accuracy and contingency, mechanical availability by machine, and bucket fill factors by fragmentation (set the fill factor from a fragmentation list on Fleet & people).

### Volumes between RLs (default without designs)

Top and bottom RL, level height, pit area at top and bottom, and the share of each level in each grade. Levels taper, are mined top down at the movement rate, and feed the schedule. Switch to the mine design when it is loaded.

### Study document

A consultant-style study built from the live model: cover, document control and revision history, table of contents, numbered sections and sub-sections, numbered tables and figures, and a footer with the document number. Sections follow a definitive feasibility study (executive summary, introduction, mining considerations, methodology, design and schedule, operations, cost estimates, financials, ESG, risks, next steps, basis). Edit any section in plain text: `{{npv}}` style tokens stay live, `[[cashflow]]` places a figure, `## ` starts a sub-section. Add, remove, reorder, switch off, set the logo and colours, then download the PDF.

### Depreciation and amortisation (ATO effective lives)

The NPV is after tax, and tax is reduced by **tax depreciation** (decline in value):

- Every capital line and fleet unit carries an **ATO asset class**, preset from the ATO effective life determination (Income Tax Assessment (Effective Life of Depreciating Assets) Determination 2025, Tables A and B). Examples: excavators and haul trucks 10 years, loaders 8, dozers 9, drill rigs 10, crushers 25, buildings and camp 40 (Division 43, 2.5%), mine development over the life of mine.
- Pick a class and the life and rate fill in; choose **Self-assessed** to type your own life.
- **Diminishing value** (200% ÷ life, the default) or **prime cost** (100% ÷ life), on the Finance page.
- Anything not written off by closure is written off in the closure year.
- D&A is a non-cash cost: it lowers taxable income, not cash. The **From EBITDA to free cash flow** table shows how it enters the NPV, and the **NPV of the tax shield** is the NPV with D&A less the NPV without it.

Check each asset class before use; the ATO updates the determination.

### Reports: PDF and PowerPoint

On the **Report** page:

- **PDF (A4)** in the brand colours: cover, executive summary, document control, key measures, executive lens, process flow, mining schedule with load and haul profile, drill and blast quantities, product and revenue by year, cost estimate and unit costs by year, fleet build-up, capital and D&A, cost build-up by step, financial results, NPV summary, EBITDA to free cash flow, discounted cash flow, revenue, finance and tax assumptions, emissions, sensitivity, break-evens, scenarios and Monte Carlo, model checks. Choose the sections to include.
- **PowerPoint (.pptx)**: 13 widescreen slides in a bright, light style (colour tiles, rounded cards, gradient cover), with charts as images and tables as real PowerPoint tables you can edit: cover, executive summary with value bridge, cash flow and NPV, mining and drill & blast, costs, capital, D&A and fleet, risk, business lens and decision, strategy, ESG and scorecard, scope and cost build-up, finance and DCF, basis and checks.

### Executive business lens and where it comes from

These pages put an operator's cost model into the language of a board and a CFO. They use frameworks from the AGSM @ UNSW Executive MBA (2026). AGSM does not endorse the tool.

| Feature | What it shows | Course source |
|---|---|---|
| Contribution and break-even (CVP) | Contribution per unit, break-even volume, margin of safety, operating leverage, from the estimate's own variable and fixed costs | Accounting and Financial Management |
| EVA and returns | EVA = NOPAT − opening invested capital × WACC each year; ROCE; DuPont split. Present value of EVA reconciles to NPV | Accounting and Financial Management; Corporate Finance |
| Decision tree and value of information | Expected value of committing now, studying first or stopping; value of perfect information; stage-gate option value | Strategy (real options); Data Analytics |
| Bid strategy (contractor view) | Win probability and expected profit by mark-up against a set number of competitors | Economics (game theory and auctions) |
| Five Forces and VRIO | Industry forces radar with evidence; resources and capabilities with implications | Strategy |
| Approach | Classical, adaptive, visionary or shaping (predictability–malleability matrix) | Strategy |
| Three Horizons | Growth options by horizon, capital, NPV and fit | Growth and Innovation |
| Implementation | Kotter's 8 steps for the change the project needs | Leadership; Disruption |
| Balanced scorecard | Financial, stakeholder and ESG, operations, learning and confidence measures | Strategy |
| Plan vs actual | Flexible budget, activity and spending variances | Accounting and Financial Management (Unit 10) |
| ESG and carbon | Scope 1 from diesel and explosives, Scope 2 from power; Safeguard Mechanism threshold (100,000 t CO2-e); optional carbon cost | Strategy; Growth and Innovation |
| Estimate confidence | Share of cost lines and value replaced with project rates instead of library placeholders | — |

Emission factors are defaults (diesel 2.68 kg CO2-e/L, grid 0.51 kg/kWh, explosives 0.17 t/t). Check them against the current National Greenhouse Accounts Factors.

### Commodities

The library covers eight commodities:

- Iron ore (DSO, rail and port)
- Gold (CIL)
- Lithium (spodumene concentrate)
- Copper concentrate
- Nickel sulphide concentrate
- Coal (CHPP, rail and port)
- Mineral sands (HMC)
- Bauxite

### Phases and steps

| Phase | Steps |
|---|---|
| **Explore** | Tenure, heritage and access; mapping, geochemistry and geophysics; exploration and resource drilling; resource and reserve estimation |
| **Study & approve** | Metallurgical testwork; engineering studies (scoping, PFS, DFS); environmental and statutory approvals |
| **Build** | Site infrastructure; pre-strip and mine development; process plant construction; indirects, owner's costs and contingency (as % of direct capital) |
| **Mine** | Clearing and topsoil; drill and blast; load and haul; ancillary fleet; dewatering; grade control; ROM and rehandle; technical services and management |
| **Process** | Crushing and screening; the commodity's main circuit; tailings and water |
| **Transport & market** | Stockpile and load-out; road haulage; rail; port and ship loading; ocean freight; marketing and sales |
| **Site support** | Site G&A, camp and FIFO; sustaining capital |
| **Close** | Progressive rehabilitation, MRF levy, final closure and monitoring |

### Costing models

Each step can use any of these models. Under **Contractor**, the price is your revenue; under **Mine operator**, the price is your cost when the step is contracted.

| Model | Price |
|---|---|
| Owner-operated | Price equals the cost build-up |
| Cost plus | Build-up × (1 + overhead) × (1 + margin) |
| Unit rate | Rate × the step's driver (e.g. $/BCM, $/t, $/t·km), with optional rise and fall. Shows the break-even rate |
| Schedule of rates | Each cost line gets its own mark-up |
| Lump sum | Fixed total, spread in proportion to the work |
| Hourly hire | Wet or dry hire rate × equipment hours from the calculator |
| Cost reimbursable | Cost × (1 + fee) + monthly management fee |
| Target cost | Cost + fee × target + share × (target − cost). The target is fixed at the base case, so risk runs show the pain/gain share working |

### Cost lines

Each line has a type, quantity, unit and rate. Tick **Cap** to capitalise and depreciate a line over its life.

| Type | Cost |
|---|---|
| Per unit | Driver × qty × rate |
| Per year | Qty × rate in each active year |
| One-off | Qty × rate in a chosen year (Y-3 … Y-1, Y1 … YN, or Closure) |
| % of capital | Percentage of Build-phase direct capital in the same year |
| % of revenue | Percentage of gross revenue in the year |

**Drivers** come from the schedule and the calculators: BCM, tonnes, tonnes processed, product (dry and wet), payable units, hectares, metres drilled, kg of explosives, holes, rig hours, excavator hours, truck hours, grade control metres, road and rail tonne-km.

### Calculators

| Step | Inputs | Outputs |
|---|---|---|
| **Drill & blast** | Burden, spacing, bench, sub-drill, diameter, stemming, explosive density, penetration rate, redrill %, % ore and % waste blasted | Holes, metres, kg, powder factor, rig hours and rigs |
| **Load & haul** | Dig rate, payload, loaded and empty speeds, fixed cycle time, year-1 haul distance and increase per year, availability and use | Excavator and truck hours and fleet numbers by year |
| **Grade control** | Metres per kt of ore | Grade control metres |
| **Road haulage** | Distance, payload, speeds, fixed time, hours per truck | Trips, truck hours and fleet |
| **Rail** | Distance | Tonne-km |

### Financial model

**Operator view**

- **Revenue.** Bulk products are priced per tonne, with a grade adjustment for iron ore and a lump premium. Gold is priced per payable ounce less refining, with the WA royalty-free ounces applied. Concentrates are priced per tonne of concentrate, or per payable metal less TC/RC.
- **Royalty.** On CFR sales with freight in scope, royalty is charged on FOB value.
- **Expenses.** Exploration and studies are expensed. Build capital and capital cost lines depreciate straight line from first production. Tax losses carry forward. Working capital follows receivable and payable days.
- **Outputs.** NPV pre- and post-tax, IRR, MIRR, payback, discounted payback, peak funding, NPV/capex, C1 and AISC per payable unit, and marginal and break-even cut-off grades.

**Contractor view**

- **Revenue and cost.** Revenue is the price of each step, cost is the build-up, and capital lines are the contractor's equipment.
- **Outputs.** Contract value, margin on price, mark-up on cost, contract NPV and a rate schedule.

**Cost-only estimates.** Turn revenue off (or let it switch off automatically for exploration or study scopes) to report total and present-value cost.

### Risk

| Tool | What it does |
|---|---|
| Tornado | Each variable ±10, 20 or 30% |
| Spider plot | The five most sensitive variables, −30% to +30% |
| Two-way grid | Any two variables against each other |
| Break-evens | How far each variable can move alone before NPV reaches zero |
| Monte Carlo | Triangular distributions on any variables, 100 to 5,000 runs; P10/P50/P90, chance of loss, histogram and S-curve |
| Scenarios | Presets (low price, high cost, downside, upside, low productivity) or custom multipliers, saved with the project |

Variables: price, FX, grade, recovery, mining rate, opex, capex, labour, energy and fuel, explosives, consumables, haul distance, productivity, discount rate and contract rates.

### Credibility notes

- **Library rates are placeholders.** Every library rate and price is an illustrative placeholder in A$ real terms. Replace them with quotes, first-principles build-ups or benchmarks before using an estimate.
- **AusIMM basis.** Study classes, contingency ranges (Table 1.1), capital build-up indirects (Table 1.2) and C1–C3 reporting follow the AusIMM Cost Estimation Handbook (2nd edition). The tool is not endorsed by The AusIMM.
- **Royalty rates.** Defaults are WA ad valorem rates for guidance. Check the current Mining Regulations.
- **Model checks.** The Results and Report pages run reconciliations and range checks; resolve any "Review" items before issuing.
- **Not advice.** Not financial advice, and not a JORC Code statement.

## Consulting quotes (OreLogic → Quotes)

**Set up once.** Under **Business details and rates**, enter your name, ABN, contact details, GST registration, payment terms and hourly rates for four roles: Principal, Senior engineer, Engineer and Drafter/analyst. The default rates are placeholders.

**Build a quote.**

1. Choose **New quote** and enter the client, contact, project and site.
2. Add services from the catalogue. Each comes with a task breakdown (hours by role) that you can edit, plus default deliverables:
   - Drill and blast design: tasks per blast, plus set-up
   - Drill and blast review
   - Short-term planning: per two-week plan, plus set-up
   - Cost estimation
   - Feasibility study: scoping, PFS or DFS, with hours scaled ×0.5, ×1 or ×2.2
   - Tender appraisal and submission
3. For each service, choose **Fixed fee**, **Time and materials** (an estimate) or a **Monthly retainer**.
4. Add expenses (flights, accommodation, vehicle, software) at cost, then set contingency, discount and deposit. GST is added at 10% if you are registered.
5. Edit the assumptions and exclusions.
6. Choose **Download quotation (PDF)**. The PDF has your letterhead, a fee summary, a task table and deliverables for each service, expenses, assumptions, exclusions, terms and an acceptance block.

**Track and store.** Set each quote's status to Draft, Sent, Accepted or Declined. Quotes are saved in this browser.

### Pricing strategy notes (review December 2026)

The quote tool works, but its defaults price you as a small consultancy selling hours. Work through these points before sending real quotes.

**1. Match the roles to a one-person business.** Default quotes cost tasks at Senior engineer, Engineer and Drafter rates. If you work alone, either:

- use one Principal rate, or
- treat the other roles as subcontractors at their cost plus a 15–25% margin.

Otherwise the effective rate understates what you earn (about A$222/h on the sample quote).

**2. Benchmark against hiring a contractor.** Clients will compare your price with hiring someone on contract. Recent WA listings (late 2026):

| Contract role | Rate |
|---|---|
| Contract mining engineer (2:1 FIFO) | About A$120–125/h + super |
| Production scheduler / mine engineer | About A$1,200–1,260/day + super |
| Site project manager | About A$1,400–1,500/day |

The A$240/h placeholder is about A$2,600 for an 11-hour day. That is defensible for a principal with SSE and Quarry Manager credentials, but only when the client is buying an outcome, not hours. Recheck these figures each year.

**3. Price deliverables, not hours.** The tools make you faster than a typical engineer, so hourly billing penalises your efficiency.

| Service | Suggested pricing |
|---|---|
| Drill and blast design | A price per blast, or a monthly design package |
| Short-term planning | Tiered subscription (for example, two-week plans plus a monthly review) |
| Drill and blast review | Fixed fee, plus an optional share of documented savings (powder factor, fragmentation, dig rate). Use the Parker Range 11,000 vs 7,200 BCM/day result as the proof point |
| Feasibility studies and tenders | Fixed fee per stage gate (scoping, PFS, DFS), so clients can stop at each gate |

**4. Hide contingency and use milestones.**

- Don't show contingency as a separate line, because clients negotiate it out. Build it into the fee and set the quote's contingency to 0%.
- Large miners rarely pay deposits. Offer milestone payments instead, and keep deposits for junior miners and new clients.

**5. Cost in the overheads of running a business.**

- Professional indemnity and public liability insurance (often a client requirement)
- GST registration once turnover passes A$75k
- Unbilled time: quoting, admin and travel
- A handling fee on expenses (for example 10%), or a daily site rate that includes travel

**6. Check your employment obligations first.** While you hold statutory roles (SSE, Quarry Manager) at your employer, outside consulting may need written approval. This matters most for work with contractors, suppliers or competitors. Check your employment contract and conflict-of-interest policy, and get legal and financial advice before you start trading. These notes are not legal or financial advice.

**Planned changes to the quote tool.** These would bring the tool in line with this advice:

- a single-principal mode with subcontractor margins
- price-per-deliverable and subscription (tiered) pricing
- an optional savings-share line for reviews
- milestone payment schedules instead of a deposit
- contingency built into the fee by default

---

## MineCAD 3D: user guide

### 1 Data

Drop files in, several at a time.

| Type | Formats |
|---|---|
| Triangulations (surfaces and solids) | Surpac `.dtm` loaded with its `.str`; DXF `3DFACE` and polyface meshes, as exported by Vulcan, Deswik or Datamine; OBJ |
| Strings (polylines and polygons) | Surpac `.str`; DXF polylines, lightweight polylines and lines |
| Block models | Vulcan CSV export (with its header preamble), Datamine `.dm` (binary, single and double precision), any CSV or text file with centroid X, Y, Z, block sizes and attributes. Headers such as `XC/YC/ZC/XINC`, `X_CENTRE/DIM_X`, `XLENGTH` and `EAST/NORTH/RL` are detected; you can correct the columns. Sub-blocked models work |

**Large block models.** Files are read in 8 MB chunks, so multi-million-block models load (a 1.7 million block Vulcan CSV takes a few seconds). Every attribute is kept; tick the grade attributes to report. The model is stored with the project in the browser and reloads when you open it. If the coordinates are local, enter the origin and bearing (read from the Vulcan header when present) and choose **Move local coordinates to world**.

| Format | Support |
|---|---|
| Vulcan CSV, CSV/TXT | Read directly |
| Datamine `.dm` | Read directly |
| Datamine `.fbm`, Vulcan `.bmf`, Surpac `.mdl`, binary Micromine `.dat` | Closed or undocumented binaries: export to CSV from the package first (text Micromine `.dat` reads directly) |

**Blocks as boxes.** Block models draw as real blocks with edges. Colour by material class or any attribute, show all blocks, only blocks inside the pits, or ore only, and click a block to read its attributes.

**Pits and levels.** Nested pit shells are handled: each pit takes only what earlier pits have not. The level builder slices from a start RL at a set interval down to the pit bottom (for example 400 RL every 6 m). The inventory and the interrogator report every pit on every level, and export a **PDF and an Excel (.xlsx) report** of the volume and tonnes of each class, with tonne-weighted grades of the selected attributes.

**Block scheduler (tab 5).** Turns pits and levels into named dig blocks, `Pit_LowerRL_HG01`, numbered from the largest block down (codes per material class, small slivers folded into the nearest block). Choose a start date, reporting period, rate, availability and working days, a sequence (pit by pit top down, staggered cutbacks, or all pits by level), the pit order and the order within a level, then run. Results: finishing date, life-of-mine chart, period table, pit and level timeline and block start and finish dates, exported to Excel and PDF. Blocks can also be entered or pasted by hand and scheduled the same way.

**Stage solids.** When a pit shell and a topography surface are loaded, MineCAD builds a closed solid for each stage: from the shell up to the topography, just inside the shell. The solids appear on the Data page, report their volume, and are what the inventory and scheduler use. With a block model loaded, the selected attributes give the tonnes and grades inside each solid.

- **Solids.** Closed triangulations are detected as solids. You can change the type of any triangulation.
- **Vulcan native files.** Vulcan `.00t` triangulations are a closed binary format, so export them to DXF first.
- **Display.** Each object has a colour, visibility and opacity.

### 2 Model

**Grid and topography**

- **Column grid.** Volumes are measured on vertical columns, 5 m by default. Each column is cut by the topography, the stage shells or solids, and the bench RLs.
- **Cell size.** Smaller cells are more accurate but slower.

**Benches.** Set a top RL and interval, or give a list of RLs.

**Stages, pits and cutbacks.** List them in mining order. A stage can be one of three things:

- a pit shell surface (mined between it and the topography)
- a closed solid
- a polygon string extruded between two RLs

Any stage can also be clipped to a plan polygon. Each stage only takes material that earlier stages have not already taken, so nested cutbacks and separate pits are both handled without double counting.

**Sequence within each bench.** The default mines from the ramp and follows the ramp's direction around the pit. MineCAD finds the ramp access point at each bench RL along the ramp string, and works out the direction from the way the ramp turns. You can also choose:

- outward from an access point
- west to east, east to west, south to north or north to south
- a clockwise or anticlockwise override

**Material classification.** Rules are checked in order and the first match wins. Each rule can combine elements with and/or, for example Fe ≥ 58 and SiO2 < 6. Classes are flagged ore or waste and have a density, or take density from a block model attribute. You choose which grades are reported. Default cut-offs are set by commodity: Fe 50/58, Au 0.5/1.5, Cu 0.3/0.8, Ni 0.5/1.2, Li2O 0.5/1.2.

### 3 Inventory

Tonnes, volume and grade by stage, bench, panel and material, with a CSV export.

### 4 Schedule (long term)

**Settings**

- Period: year, quarter or month
- Capacity: BCM or tonnes per period
- Sinking rate: benches per stage per period
- Stages: one after another, or together as cutbacks with a lag in benches
- Maximum number of active stages

**Drill and blast.** Optional. Separate ore and waste patterns turn it into a whole cycle, reporting holes, drill metres and explosives each period.

**Outputs**

- Summary KPIs and a tonnes-by-material chart
- Period table and a numbered assumptions list
- Bench sequence Gantt chart
- 3D view of the pit coloured by mining period
- Landscape PDF report with a 3D snapshot, and CSV
- **Send to OreLogic**: in the standalone MineCAD tab, rolls the schedule up to years for **Import from MineCAD**. Inside OreLogic the button is **Use this schedule in the estimate** and applies it directly.

### Block model interrogator

- **Constrain** to the stages (pit shells or solids), to below the topography, or to the whole model.
- **Classify** by the material rules (combinations of elements), or by one attribute with cut-offs or text categories.
- **Report** volume, tonnes and grades per bench and class, as a PDF (with a 3D snapshot) or CSV.

### Manual volumes

With no files, enter a bench inventory by stage, top RL, bottom RL, material, BCM, density and grades, or paste it from Excel. The same scheduler and reports apply.

### Projects and the 3D view

**Projects.** MineCAD projects, with their files, are saved in this browser's IndexedDB storage. Open, delete or start new from **Projects**. **Open the demo pit** loads a synthetic test pit. (Inside OreLogic, Mine design uses the estimate's project instead.)

**3D view**

| Action | Control |
|---|---|
| Rotate | Drag, or arrow keys |
| Pan | Right-drag or shift-drag |
| Zoom | Scroll, or + and − |
| Fit | Double-click or F |
| Probe | Click a surface: easting, northing, RL and the object; on the pit surface also stage, bench and mining period |
| Measure | Choose **Measure**, click two points: slope and plan distance, ΔRL, grade and bearing |

- **Views:** 3D, plan (north up) and sections looking N, S, E and W; compass and scale bar.
- **Colour by:** objects, blocks, bench, material, mining period or interrogation. **Benches** and **Periods** draw a real pit surface: smooth topography, flat bench floors and vertical faces, cut into the ground.
- **Display** panel: faces, faces + edges or edges only (also per object on the Data page); colour by elevation; contours at any interval; string width; sun direction and height; vertical exaggeration; RL clipping; orthographic camera; ground grid; and **cut the pit into the topography**, which hides design surfaces where they sit on the ground and the ground where the pit lies below it.
- **Save image.**

## BlastBench additions

- **3D view**: collars, stemming in grey, the charge column coloured by hole type, firing time, charge or bench, with the pit design underneath; plan and section views.
- **Control row**: before the tie, choose the control row per block (or for all blocks): auto control line, front row at the free face, a row number, or a drawn control line. *Echelon from control row* ties the control row at the row delay and each row back hole to hole.
- **Rows and starting point once for all blocks**: with *All blocks* selected, row direction, first hole and tie style apply to every block.
- **Ramps on grade**: holes between the floor toe and the crest where the design slopes gently are drilled with their toes on the ramp grade.
- **Precon**: double or triple bench per block (or a `precon` label in the block master) drills to the next level; ramp holes in precon follow the grade down.
- **Nonel summary**: surface connectors by delay and length, downhole detonators by delay and length, and the lead-in, on the tie-up map, the summary table and the design sheet.
- **Design summary sheet**: the first map in the PDF. Company name, logo and colours (brand, Parker Range palette or classic), project block, pattern columns (production, precon, ramp, wall), totals, Nonel summary, comments, design checklist and sign-off.

## Mine Scheduling: user guide

Built to produce the same weekly plan as the **Parker Range Planning Template v2**, with the same inputs.

| Page | Input (same columns as the template sheet) |
|---|---|
| Plan setup | Site, week start, people, branding (logo, company, footer), **colour theme** (brand or the template colours) |
| Block data | Copy **only columns A to D** of the Data sheet (Shot, Actual Total Block Volume, Block, Flitch) and paste anywhere on the page: it loads straight away. Columns E to K (Shot ID, Material, Classification, Pit, Bench RL, Pattern, Shot+Block_ID) are filled in. Choose replace or add, and undo the last paste |
| Excavator plans | EX sheets: shift hours (scheduled, maintenance, not required), dig rate, and the blocks in dig order with % to mine and lock BCM. Hours fill shift by shift |
| Drill & blast | Drill and blast schedule sheets: shots, patterns, rigs, hours, explosive per hole, days load to fire. Drill complete, load and fire dates are calculated |
| Actuals, Last week plan | Last week's mining, drilling and blasting by day for conformance |
| Report content | Commentary, images (weather, workshop, ROM, dumps, dewatering), geology status, ancillary works |

Paste straight from Excel or a CSV; a header row is skipped.

**Weekly report**: cover and 18 pages in the template's order: introduction, last week conformance, weekly plan summary, weather, workshop, drill and blast plan, schedule and images, geology, mining schedule weeks 1 and 2, mining, broken stock, ancillary, ROM balances, ROM, waste dumps, dewatering. Download as PDF.

**File**: export and import the plan file, **roll forward one week** (week 2 becomes week 1), and **issue plan** to keep a dated copy.

### BlastBench 3D

After designing a blast, choose **3D view** next to the zoom buttons. Holes are drawn from collar to toe and coloured by hole type, firing time, charge or bench, with the bench toe outlines shown.

## Roadmap

| Stage | Scope | Status |
|---|---|---|
| 1 | OreLogic estimator, client projects, process library, financial model, risk, PDF report | **Done** |
| 2 | MineCAD 3D, block model interrogator, ramp-led long-term schedule with drill and blast, MineCAD to OreLogic link, BlastBench 3D, consulting quotes | **Done** |
| 3 | OreLogic v3: guided workflow, built-in MineCAD with depth-driven haulage and CAD drill and blast quantities, executive business lens (CVP, EVA, decisions, bid strategy, strategy frameworks, ESG), plan vs actual, executive PDF section | **Done** |
| 4 | OreLogic v4: one costing tool (Fleet Costs merged as Fleet & people), its own Mine design with auto-update, project versions, archive and recovery, NPV summary and discounted cash flow; MineCAD viewer with shaded faces, edges, contours, thick strings, pit surface, probe and measure | **Done** |
| 4a | OreLogic v4.1: tax D&A on ATO effective lives in the NPV, PowerPoint deck, brand PDF report, more charts. Mine Scheduling v2 on the Parker Range template. MineCAD large block models (Vulcan CSV, Datamine .dm) and stage solids | **Done** |
| 5 | Quote tool pricing changes (see Pricing strategy notes). Next ideas: short-term plans from MineCAD solids (feeding Mine Scheduling); drill and blast designs on MineCAD bench solids; blending targets and plant-constrained scheduling; quotes linked to OreLogic estimates | Planned |

## Source code

The readable source for the tools is **not** in this public repository, because the tools are password-protected. Keep the private source bundle (`Mining-Tools-source.zip`) somewhere private (OneDrive, for example) and attach it when you start a new chat to continue development.

| Path | Contents |
|---|---|
| `est/lib.js` | Library: phases, steps, cost lines, commodities, costing models, presets |
| `est/engine.js` | Engine: schedule, calculators, pricing, financial model, checks, risk |
| `est/charts.js` | SVG charts, icons and the process-flow schematic |
| `est/ui.js` | Pages, guided workflow, Mine design link, project storage and events |
| `est/fleet.js`, `est/fleetui.js` | Fleet and crew build-up engine and pages, quick estimators |
| `est/sens.js`, `est/study.js`, `est/tips.js` | AGSM sensitivity and scenarios; the study document; hover notes |
| `est/ato.js` | ATO effective life classes and helpers |
| `est/pptx.js`, `est/deck.js` | PowerPoint writer (no libraries) and the OreLogic deck |
| `est/versions.js` | Project versions, archive and recovery |
| `est/biz.js` | Executive lens: CVP, EVA, decisions, bid, strategy frameworks, plan vs actual and the PDF executive section |
| `est/pdf.js` | PDF report writer (no external libraries) |
| `est/quotes.js` | Consulting quotes |
| `est/shell.html` | Page shell and styles |
| `cad/gl3d.js` | WebGL 3D viewer v2: lit faces, edges, contours, thick lines, pit surface mesh, probe and measure (no external libraries) |
| `cad/bsched.js`, `cad/xlsx.js` | Pit and level reports and the block scheduler; Excel writer (no libraries) |
| `cad/bmload.js` | Streaming block model reader (CSV, Vulcan CSV, Datamine .dm) |
| `cad/core.js` | MineCAD loaders, column-grid geometry, classification, sequencing, scheduler |
| `cad/ui.js`, `cad/shell.html`, `cad/assemble.js` | MineCAD app; assembles to `cad.html` |
| `cad/pdflib.js` | Shared PDF writer (tables, charts, JPEG snapshots) |
| `cad/bb3d.js` | BlastBench 3D overlay, injected at build |
| `est/assemble.js` | Combines the files above into `est.html`, embedding `cad.html` (so assemble MineCAD first) |
| `sched2/model.js`, `sched2/report.js`, `sched2/app.js`, `sched2/shell.html`, `sched2/assemble.js` | Mine Scheduling v2 (calculations, 18-page report, app); assembles to `sched_v2.html`, copied to `sched.html` (the old version is kept as `sched_v1_legacy.html`) |
| `academy.html` | Training: the animated course (Training tab) |
| `blastbench.html`, `sched.html` | The other tools; `shim.js` and the theme CSS files support them. `costs.html` (Fleet Costs classic) is retired from the workspace and kept only for reference |
| `tools.tpl.html` | Workspace template (lock screen and tabs) |
| `build.js` | Encrypts all tools into `tools.html` |

To rebuild:

```
node cad/assemble.js
node est/assemble.js
node sched2/assemble.js && cp sched_v2.html sched.html
node build.js [password]
```

Then upload the new `tools.html`. Without a password argument, `build.js` uses the current password.
