# Inventory Policy Simulator

A Python command-line program for a small fictional shop: it validates and imports the product
catalogue and 90 days of sales into SQLite, summarises the history with SQL, simulates 60 days of
future demand with NumPy and compares two replenishment policies under a **shared storage limit**
(total stock ≤ 300 units). Bocconi *Advanced Python* group project.

## How it works

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "class": {"htmlLabels": false}} }%%
flowchart LR
    CFG["config/*.toml<br/>paths · seed · policies"] --> CLI
    CSV["data/products.csv<br/>data/historical_sales.csv"] --> VAL["validation.py<br/>schema, duplicates,<br/>missing days, negatives"]
    CLI["cli.py / workflow.py"] --> VAL
    VAL -->|valid| DB[("SQLite<br/>database.py")]
    VAL -->|invalid| REP1["validation_report.txt"]
    DB --> SUM["reporting.py<br/>SQL summaries, best sellers"]
    DB --> SIM["simulation.py<br/>NumPy demand, 60 days"]
    POL["policies.py<br/>replenishment rules +<br/>storage sharing"] --> SIM
    SIM --> OUT["results/<br/>daily_simulation.csv<br/>policy_comparison.csv<br/>product_comparison.csv<br/>report.txt"]
    SUM --> OUT
```

## Repository structure

```
.
├── Readme.md                      # this page
├── Submission/                    # the project (run every command from here)
│   ├── Readme.md                  # code guide: every file explained, with diagrams
│   ├── requirements.txt
│   ├── inventory_simulator/       # the package
│   │   ├── cli.py, workflow.py    # commands and orchestration
│   │   ├── config.py              # TOML configuration
│   │   ├── validation.py          # input checks
│   │   ├── database.py            # SQLite schema and import
│   │   ├── reporting.py           # SQL summaries
│   │   ├── simulation.py          # NumPy demand simulation
│   │   ├── policies.py            # replenishment policies
│   │   └── money.py               # exact money arithmetic
│   ├── tests/                     # unit and workflow tests
│   ├── inventory_student_sample_files/   # sample data, configs, expected results
│   ├── Docs/
│   │   ├── Installation_And_Usage.md     # install, commands, file formats
│   │   ├── Design_Note.md                # design choices, limits, contributions
│   │   ├── Note_Orale.md                 # oral-exam notes (Italian)
│   │   └── Presentation_Group_15.pdf     # 5-minute presentation as submitted
│   └── Notebooks/
│       ├── 1_Trend_Vendite.ipynb         # 90-day sales history + simulated demand
│       ├── 2_Pnl_Simulazioni.ipynb       # cumulative operating result of the 4 scenarios
│       └── 3_Estensione_Storage.ipynb    # storage extension step by step, 100-seed check
└── Team_Materials/
    ├── Readme.md
    ├── Project_Specifications.pdf        # the assignment
    ├── Slides_5_Min.pdf, Script_5_Min.md         # 5-minute presentation and demo script
    └── Slides_10_Min.pdf/.pptx, Script_10_Min.md # 10-minute presentation and speaker script
```

Python code, tests and the sample files keep lowercase names: Python imports and test discovery
need them, and the sample file names are fixed by the assignment and the configuration files.

## Branches

- [`submitted`](https://github.com/tommasomarrucci/Inventory-Policy-Simulator/tree/submitted): the project exactly as it was handed in (identical to the submitted zip).
- `main`: the same project plus study material added afterwards (the code guide, analysis notebooks and oral-exam notes), with the folders and documents renamed for clarity. The application code is unchanged.

## Quick start

```sh
cd Submission
python3 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt

CONFIG=inventory_student_sample_files/config/storage.toml
python -m inventory_simulator --config $CONFIG init      # create the database tables
python -m inventory_simulator --config $CONFIG import    # validate + import the CSV files
python -m inventory_simulator --config $CONFIG summary   # historical SQL summaries
python -m inventory_simulator --config $CONFIG best-sellers 2026-01-01 2026-01-31
python -m inventory_simulator --config $CONFIG run       # simulate and write all outputs
python -m inventory_simulator --config $CONFIG runs      # list saved simulation runs

python -m tests.run_tests                                 # test suite
```

Results are written to `inventory_student_sample_files/results/storage/`. With the same files,
configuration and seed the numbers are identical on every run. Use `config/core.toml` for the
comparison without the storage limit.

Requirements: Python 3.11+ (uses `tomllib`), NumPy ≥ 1.26 and < 3.
Full details: [Installation_And_Usage.md](Submission/Docs/Installation_And_Usage.md) · how the code works, file by file: [Submission/Readme.md](Submission/Readme.md) · design choices: [Design_Note.md](Submission/Docs/Design_Note.md).

## Windows demo

From `Submission/`, in PowerShell:

```powershell
$DEMO_DIR = Join-Path $env:TEMP ([guid]::NewGuid().ToString())
New-Item -ItemType Directory -Path $DEMO_DIR | Out-Null
Copy-Item -Path "inventory_student_sample_files/config", "inventory_student_sample_files/data" -Destination $DEMO_DIR -Recurse
$CONFIG = Join-Path $DEMO_DIR "config/storage.toml"
python -m inventory_simulator --config "$CONFIG" run
Invoke-Item (Join-Path $DEMO_DIR "results/storage/policy_comparison.csv")
```
