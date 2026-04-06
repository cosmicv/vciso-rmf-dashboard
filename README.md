# vCISO RMF Dashboard

A self-contained, browser-based executive dashboard for tracking NIST Risk Management Framework (RMF) activity across client environments. No server, no install, no dependencies — open the HTML file in any modern browser and go.

---

## What It Does

The dashboard gives a vCISO or security program manager a single pane of glass for:

- Tracking risks across systems and business units aligned to NIST RMF steps
- Monitoring POA&M (Plan of Action & Milestones) items and their aging against target dates
- Visualizing risk concentration by RMF step, likelihood/impact heatmap, and status breakdown
- Adding, editing, and deleting risk entries directly in the app
- Importing client data from Excel and exporting back out

---

## Files

| File | Description |
|------|-------------|
| `vciso_rmf_dashboard_with_poam.html` | The entire application — open this in a browser |
| `vciso_rmf_sample_data_with_poam.xlsx` | Sample dataset in the expected format for import |

---

## How to Use

### Opening the Dashboard
Double-click `vciso_rmf_dashboard_with_poam.html` to open it in your default browser. It loads with a built-in sample dataset so you can explore before importing real data.

### Importing Client Data
1. Prepare your Excel workbook using the column structure below
2. Click **Import Excel** in the top-left
3. Select your `.xlsx` or `.xls` file
4. The dashboard reloads instantly with your data

Your data is saved to browser `localStorage` — it persists between sessions on the same machine/browser without needing to re-import.

### Exporting Data
Click **Export Excel** to download the current dataset (including any edits made in the app) as a `.xlsx` file.

### Downloading a Template
Click **Download Template** to get the current dataset exported as a starting-point template for a new client.

### Resetting to Sample Data
Click **Reset Sample Data** to wipe the current dataset and reload the built-in example entries.

---

## Adding and Editing Entries

### Add a New Risk
Click the green **+ Add New Risk** button (available in the hero area, Risk Register tab, and POA&M tab). Fill in the form and click **Save Entry**.

### Edit an Existing Entry
Click the **Edit** button on any row in the Risk Register or POA&M table, or on any card in the Overview tab. The form opens pre-populated — make your changes and save.

### Delete an Entry
Click the **Delete** button on any row. You'll be prompted to confirm before the entry is removed.

All changes are saved to localStorage automatically.

---

## Excel Workbook Format

The dashboard accepts any `.xlsx` file with a header row. Column names are flexible — the importer recognizes both camelCase and "Title Case" variants.

| Column | Accepted Names | Description |
|--------|---------------|-------------|
| id | `id`, `ID` | Unique numeric identifier |
| system | `system`, `System` | System or application name |
| businessUnit | `businessUnit`, `Business Unit` | Owning business unit |
| rmfStep | `rmfStep`, `RMF Step` | One of: Prepare, Categorize, Select, Implement, Assess, Authorize, Monitor |
| controlFamily | `controlFamily`, `Control Family` | NIST control family (e.g. AC, CM, AU) |
| controlId | `controlId`, `Control ID` | Specific control (e.g. AC-2) |
| riskTitle | `riskTitle`, `Risk Title` | Short description of the risk |
| owner | `owner`, `Owner` | Team or individual responsible |
| likelihood | `likelihood`, `Likelihood` | 1–5 scale |
| impact | `impact`, `Impact` | 1–5 scale |
| score | `score`, `Score` | Risk score (auto-calculated as likelihood × impact if omitted) |
| status | `status`, `Status` | Open, In Progress, or Mitigated |
| targetDate | `targetDate`, `Target Date` | Remediation target date (YYYY-MM-DD) |
| lastReview | `lastReview`, `Last Review` | Date of last review (YYYY-MM-DD) |
| evidenceStatus | `evidenceStatus`, `Evidence Status` | Missing, Partial, or Complete |
| poam | `poam`, `POAM` | Yes or No — whether this is an active POA&M item |

---

## Dashboard Tabs

### Overview
- **KPI tiles** — Tracked Risks, Critical Risks (score ≥ 15), Open Items, Active POA&M count, Mitigation Rate
- **Risk Distribution by RMF Step** — bar chart of item count per step
- **Status Overview** — pie chart of Open / In Progress / Mitigated
- **Top Risks** — highest-scoring items in the current filtered view, with quick Edit access

### Risk Heatmap
Likelihood × Impact grid (5×5) color-coded by risk score. Each cell shows the count of risks at that intersection.

| Score | Color | Level |
|-------|-------|-------|
| 1–4 | Green | Low |
| 5–9 | Yellow | Moderate |
| 10–14 | Amber | High |
| 15–25 | Red | Critical |

### RMF Pipeline
Line chart showing average risk score at each of the seven NIST RMF steps. Useful for identifying which phase of the framework has the highest residual risk concentration.

### POA&M
Table of all active remediation items (POAM = Yes, Status ≠ Mitigated), sorted by risk score descending. Includes aging calculated against target dates — overdue items are highlighted in red.

### Risk Register
Full filterable table of all risks. Supports search (system, owner, risk title, control ID) and dropdown filters for RMF Step and Status. Edit and Delete available on every row.

---

## Filtering

The filter bar (below the KPI tiles) applies to the Overview top-risk cards and the Risk Register tab:

- **Search** — matches against system name, business unit, risk title, owner, control family, and control ID
- **RMF Step** — filter to a single step
- **Status** — filter to Open, In Progress, or Mitigated

The POA&M tab is not affected by filters — it always shows all active POA&M items.

---

## Risk Scoring

Risk score = **Likelihood × Impact** (both on a 1–5 scale, max score 25).

| Score Range | Level |
|-------------|-------|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–14 | High |
| 15–25 | Critical |

When adding or editing entries in the app, the score is auto-calculated from the Likelihood and Impact dropdowns and shown as a live preview in the form.

---

## Data Persistence

Data is stored in browser `localStorage` under the key `vciso-rmf-dataset`. This means:

- Data persists between sessions on the same browser/machine without re-importing
- Data is **not** shared across browsers or devices
- Clearing browser storage will reset the dashboard to sample data
- Use **Export Excel** regularly to maintain a portable copy of your data

---

## Browser Compatibility

Works in any modern browser (Chrome, Edge, Firefox, Safari). No internet connection required after the initial page load — Chart.js and SheetJS are loaded from CDN on first open; after that the page functions offline.

---

## Typical Use Cases

- **Monthly client reporting** — import the client's current risk register, review KPIs and heatmap, export for the report appendix
- **Quarterly governance reviews** — track POA&M aging, flag overdue items, update statuses
- **Onboarding posture summaries** — load initial assessment findings, generate executive snapshot
- **POA&M tracking** — monitor active remediation items and due dates between assessments
