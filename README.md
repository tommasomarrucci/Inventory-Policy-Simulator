# Inventory Policy Simulator

A Python command-line program for a small fictional shop: it validates and imports the product
catalogue and 90 days of sales into SQLite, summarises the history with SQL, simulates 60 days of
future demand with NumPy and compares two replenishment policies under a **shared storage limit**
(total stock ≤ 300 units). Bocconi *Advanced Python* group project.

## How it works

```mermaid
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
├── submission/
│   ├── inventory_simulator/      # the package
│   │   ├── cli.py, workflow.py   # commands and orchestration
│   │   ├── config.py             # TOML configuration
│   │   ├── validation.py         # input checks
│   │   ├── database.py           # SQLite schema and import
│   │   ├── reporting.py          # SQL summaries
│   │   ├── simulation.py         # NumPy demand simulation
│   │   ├── policies.py           # replenishment policies
│   │   └── money.py              # exact money arithmetic
│   ├── tests/                    # unit and workflow tests
│   ├── inventory_student_sample_files/   # sample data, configs, expected results
│   ├── README.md                 # code guide: every file explained, with diagrams
│   ├── README2.md                # install, commands, file formats
│   ├── DESIGN_NOTE.md
│   ├── NOTE_ORALE.md             # oral-exam notes (Italian)
│   ├── sales_trends.ipynb        # 90-day sales history + simulated demand
│   ├── pnl_simulazioni.ipynb     # cumulative operating result of the 4 scenarios
│   ├── estensione_storage.ipynb  # storage extension step by step, 100-seed check
│   └── Inventory_Profitability_Simulator Group 15.pdf   # 5-minute presentation
└── team_materials/               # assignment, 10-minute presentation, rehearsal notes
```

## Branches

- [`submitted`](https://github.com/tommasomarrucci/Adcvanced-Python/tree/submitted): the project exactly as it was handed in (identical to the submitted zip).
- `main`: the same project plus study material added afterwards: the code guide, analysis notebooks and oral-exam notes. The application code is unchanged.

## Quick start

```sh
cd submission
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
Full details: [submission/README2.md](submission/README2.md) · how the code works, file by file: [submission/README.md](submission/README.md) · design choices: [DESIGN_NOTE.md](submission/DESIGN_NOTE.md).

## Windows demo

From `submission/`, in PowerShell:

```powershell
$DEMO_DIR = Join-Path $env:TEMP ([guid]::NewGuid().ToString())
New-Item -ItemType Directory -Path $DEMO_DIR | Out-Null
Copy-Item -Path "inventory_student_sample_files/config", "inventory_student_sample_files/data" -Destination $DEMO_DIR -Recurse
$CONFIG = Join-Path $DEMO_DIR "config/storage.toml"
python -m inventory_simulator --config "$CONFIG" run
Invoke-Item (Join-Path $DEMO_DIR "results/storage/policy_comparison.csv")
```
