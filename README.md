# BOM-Based Stock Reconciliation & Sequential Shortage Reporting System

> **Python | Pandas | NumPy | Excel Automation | BOM Analysis | Inventory Reconciliation | Material Planning**

An end-to-end Python data-processing project that reconciles inventory with customer production schedules and Bill of Materials (BOM) structures to identify component shortages, assess production readiness, and support material procurement planning.

**Portfolio-data notice:** This repository uses fully synthetic, demonstration datasets. All material codes, customer and supplier names, quantities, prices, and operational scenarios are fictional. No employer, customer, supplier, or confidential business data is included.

---

## Project at a Glance

| Area | Description |
|---|---|
| Business domain | Manufacturing, materials planning, inventory and procurement |
| Main objective | Identify component-level shortages against production demand |
| Processing | Python, Pandas and NumPy |
| Input sources | Reconciled stock, schedule vs. supply, BOM and supplier purchase history |
| Allocation method | Sequential, schedule-priority-based stock allocation |
| Deliverable | Five-sheet Excel report with shortage and status highlighting |

---

# 1. Problem Solving Using the STAR Framework

## S — Situation

Production planning requires the availability of every component used in a finished or semi-finished product. Inventory quantities, customer schedules, BOM structures, and supplier information are often maintained in separate Excel/SAP extracts.

Reviewing these files independently makes it difficult to determine:

- Whether available stock can support the next day's production plan.
- Which components will become short when schedule lines are considered in priority order.
- What material gaps remain after considering customer supply quantities.
- Whether net inward gate entries are keeping pace with the full monthly BOM requirement.
- Which suppliers are associated with the components requiring procurement follow-up.

A simple comparison of total stock against total demand is not sufficient when stock must be allocated sequentially across schedule lines.

## T — Task

Develop a reusable Python workflow to combine the separate data sources, calculate component requirements through BOM explosion, allocate stock in schedule priority order, and generate structured reports for:

1. Tomorrow's production plan.
2. Remaining monthly balance demand (`Sch. Qty - Supply Qty`).
3. Full monthly schedule requirement versus net gate entry (`Net_Qty_103`).

The workflow should also standardize units, apply defined BOM exclusions, map supplier details, and make shortage conditions easy to identify in the final Excel output.

## A — Action

### 1. Data ingestion and preparation

The workflow reads four SAP-style Excel extracts:

- **Reconciled Stock:** Uses `Final_Closing_Stock` from the `Reconciled_Stock` sheet as the initial stock reference.
- **Net 103 Breakdown:** Uses `Net_Qty_103` from the gate-entry breakdown.
- **Schedule vs. Supply:** Uses customer, material, schedule, supply, and tomorrow production quantities.
- **BOM:** Maps parent materials to their child components, BOM quantities, descriptions, and units.
- **Supplier / ME2M extract:** Maps materials to distinct supplier codes and supplier names.

The stock workbook supports dynamic header detection by scanning the first 15 rows for required header combinations. This allows title rows or report banners above the actual table headers.

Data preparation includes whitespace normalization, numeric type conversion, removal of non-material summary/footer rows, and handling of missing numeric values.

### 2. BOM filtering and unit normalization

Before BOM explosion, the workflow applies the documented exclusion rules:

- Excludes child material codes `12018520`, `12018247`, and `12018258`.
- Excludes child material codes beginning with `16` or `15`.
- Excludes child descriptions containing `pvc sleeve` (case-insensitive).

Unit normalization is applied so stock and BOM requirements can be compared consistently:

- `G` → `KG` by dividing by 1,000.
- `MM` → `M` by dividing by 1,000.
- `ROL` → `M` for the applicable tape conversion logic.
- Tape stock descriptions are checked for dimension patterns such as `18X20` or `10MMX50 MTR`, and the extracted length multiplier is applied according to the implemented conversion rules.

### 3. Requirement calculation

The BOM is exploded against each customer schedule line to calculate component-level demand.

**Tomorrow's production requirement**

```text
Total Required Qty = tommorow_production × BOM Qty per Unit
```

**Monthly balance requirement**

```text
Monthly Balance Shortage = max(0, Sch. Qty - Supply Qty)

Monthly Balance Required Qty =
    Monthly Balance Shortage × BOM Qty per Unit
```

**Full monthly schedule requirement**

```text
Full Monthly Schedule Required Qty =
    Sch. Qty × BOM Qty per Unit
```

### 4. Sequential stock allocation

Stock is allocated in the original schedule order using `Schedule_Line_No`. Earlier schedule lines receive allocation priority over later lines.

For each component:

```text
Prior Consumed =
    Cumulative Required Qty - Current Line Required Qty

Available Stock Before Line =
    max(0, Initial Stock - Prior Consumed)

Stock Allocated =
    min(Required Qty, Available Stock Before Line)

Shortage Qty =
    Required Qty - Stock Allocated

Remaining Stock After Line =
    max(0, Available Stock Before Line - Required Qty)
```

This allocation method is applied separately to:

- Tomorrow's production plan.
- Monthly balance demand (`Sch. Qty - Supply Qty`).

The line-by-line allocation trace makes it possible to see where stock is consumed and where shortages begin.

### 5. Net 103 inward adherence

The workflow compares each component's full monthly schedule requirement with its net inward gate-entry quantity.

```text
Adherence = Net_Qty_103 / Total Monthly Requirement
```

When the total monthly requirement is zero, adherence is set to `0.00` to avoid division by zero.

The net inward quantity is sourced from the supplied `Net_Qty_103` field, which represents the net of movement types `103`, `104`, and `122` as prepared in the input report.

### 6. Supplier mapping and reporting

Supplier details are extracted from the ME2M-style purchase history:

- Supplier code and supplier name are separated from `Supplier/Supplying Plant`.
- Duplicate material-supplier records are removed.
- Distinct supplier codes and names are grouped by material.
- Supplier information is joined to the component-level shortage analysis.

The final Excel workbook uses frozen headers, filters, readable formatting, and shortage/status highlighting.

## R — Result

The workflow produces a consolidated five-sheet Excel report that turns separate stock, schedule, BOM, and supplier extracts into an actionable material-planning view.

The generated workbook contains:

| Output sheet | Purpose |
|---|---|
| `Shortage_Pivot_Summary` | Schedule-line-level shortage and build status |
| `Component_Shortage_Summary` | Component-wise stock, requirement, shortage, and supplier view |
| `Sequential_BOM_Stock_Shortage` | Detailed sequential allocation trace for tomorrow's production |
| `Sequential_Monthly_BOM_Shortage` | Detailed sequential allocation trace for monthly balance demand |
| `Monthly_Req_vs_Net_103` | Full monthly component requirement versus net inward quantity and adherence |

The reports help users focus attention on shortage components, affected schedule lines, remaining stock, and associated supplier information.

> **Note:** This repository demonstrates the workflow with synthetic data. Any quantified business impact, time saving, or operational result should be measured and validated separately before being claimed.

---

## 2. Workflow

```text
Reconciled Stock ─────┐
Schedule vs. Supply ──┤
BOM Structure ────────┼──> Data Cleaning & Validation
ME2M Supplier Data ───┘              |
                                     v
                           BOM Filtering & Unit
                               Normalization
                                     |
                                     v
                                BOM Explosion
                                     |
                 ┌───────────────────┼───────────────────┐
                 v                   v                   v
          Tomorrow Plan       Monthly Balance      Full Monthly
          Requirement          Requirement          Requirement
                 |                   |                   |
                 v                   v                   v
          Sequential Stock   Sequential Stock      Net 103
             Allocation         Allocation          Adherence
                 |                   |                   |
                 └───────────────────┼───────────────────┘
                                     v
                         Five-Sheet Excel Report
```

---

## 3. Technology Stack

- **Python** — workflow development and business-rule implementation.
- **Pandas** — Excel ingestion, data cleaning, joins, grouping, BOM explosion, and cumulative calculations.
- **NumPy** — numerical calculations and conditional logic.
- **OpenPyXL** — Excel workbook formatting and report generation.
- **Jupyter Notebook** — development, testing, and documentation.

---

## 4. Repository Structure

The filenames below are suggested. Update them to match the actual names committed to your repository.

```text
bom-stock-shortage-analysis/
│
├── data/
│   ├── input/
│   │   ├── reconciled_stock_synthetic.xlsx
│   │   ├── schedule_vs_supply_synthetic.xlsx
│   │   ├── bom_synthetic.xlsx
│   │   └── me2m_purchase_history_synthetic.xlsx
│   │
│   └── output/
│       └── sequential_bom_stock_shortage_synthetic.xlsx
│
├── notebooks/
│   └── bom_stock_shortage_analysis.ipynb
│
├── README.md
└── requirements.txt
```

Do not commit confidential company exports, credentials, or real supplier/customer information.

---

## 5. Setup and Execution

### Prerequisites

- Python 3.9 or later.
- The four synthetic input Excel workbooks.
- Jupyter Notebook or JupyterLab.

### Install dependencies

```bash
pip install pandas numpy openpyxl jupyter
```

Alternatively, create a `requirements.txt`:

```text
pandas
numpy
openpyxl
jupyter
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### Run the notebook

```bash
jupyter notebook
```

Open the project notebook, confirm that the input file paths in the code match your local folder structure, and run the cells in sequence.

The notebook writes the consolidated Excel report to the output path configured in the code.

---

## 6. Synthetic Data and Confidentiality

All datasets in this public portfolio are synthetic and created only to demonstrate the analytical workflow.

- Material codes and descriptions are fictional.
- Customer and supplier names are fictional.
- Stock, production, purchase, and schedule quantities are fabricated.
- Purchase prices and dates are fabricated.
- No actual company workbook, transaction, or commercial information is published.

The synthetic data is designed to include both sufficient-stock and shortage scenarios so the output reports can demonstrate the project's logic.

---

## 7. Validation Considerations

Before using a similar workflow in a live planning environment, validate:

1. Stock source and closing-stock reconciliation.
2. Movement-type treatment used to derive `Net_Qty_103`.
3. BOM validity, component quantities, and exclusion rules.
4. Unit conversion assumptions, especially tape and roll conversions.
5. Schedule priority and stock allocation order.
6. Supplier mapping and duplicate handling.
7. Output totals against independently reconciled sample cases.

Quantities should only be aggregated across compatible units. For example, `KG`, `M`, and `NOS` must not be combined into one total quantity.

---

## 8. Key Learning Outcomes

- Translating a manufacturing material-planning problem into a reproducible data workflow.
- Integrating multiple Excel/SAP-style datasets using Pandas.
- Exploding BOM structures to calculate component-level demand.
- Implementing schedule-priority-based sequential allocation.
- Applying unit normalization and business-specific exclusion rules.
- Reconciling monthly material requirements with net inward quantities.
- Producing structured, stakeholder-friendly Excel reports.

---

## Author

**Narender Singh Yadav**  
Data Analytics | Python Automation | Inventory & Procurement Analytics

---

*This project is an independent portfolio demonstration using synthetic data. It is not an official system, report, or endorsement of any employer.*
