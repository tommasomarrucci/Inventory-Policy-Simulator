# Inventory and Profitability Simulator: guida al codice

Questa pagina spiega **tutto il codice, file per file**, con schemi che GitHub disegna da solo.
Per installare il programma, lanciare i comandi e riprodurre i risultati consegnati c'è
[**Installation_And_Usage.md**](Docs/Installation_And_Usage.md); le scelte di progetto sono in [Design_Note.md](Docs/Design_Note.md).

> **In una frase:** il programma legge il catalogo e 90 giorni di vendite di un negozio, li controlla,
> li salva in SQLite, simula 60 giorni di domanda futura con NumPy e confronta due politiche di
> riordino sotto un limite di 300 unità di magazzino (estensione B), scrivendo CSV e un report.

## Indice

1. [Mappa delle cartelle](#1-mappa-delle-cartelle)
2. [Architettura: chi chiama chi](#2-architettura-chi-chiama-chi)
3. [Cosa succede quando lanci `run`](#3-cosa-succede-quando-lanci-run)
4. [I file uno per uno](#4-i-file-uno-per-uno)
5. [Il database](#5-il-database)
6. [Le classi](#6-le-classi)
7. [Un giorno di simulazione](#7-un-giorno-di-simulazione)
8. [Errori e codici di uscita](#8-errori-e-codici-di-uscita)
9. [Seguire un dato dall'input all'output](#9-seguire-un-dato-dallinput-alloutput)
10. [I test](#10-i-test)
11. [Concetti del corso: dove sono](#11-concetti-del-corso-dove-sono)
12. [Notebook e note per l'orale](#12-notebook-e-note-per-lorale)
13. [Ordine di lettura consigliato](#13-ordine-di-lettura-consigliato)

---

## 1. Mappa delle cartelle

```text
Submission/
├── inventory_simulator/          il programma (un pacchetto Python)
│   ├── __main__.py               permette "python -m inventory_simulator"
│   ├── __init__.py               versione del pacchetto
│   ├── cli.py                    riga di comando: parole -> comando -> codice di uscita
│   ├── config.py                 legge e controlla il file TOML -> Settings
│   ├── validation.py             legge e controlla i CSV -> record + elenco di problemi
│   ├── database.py               SQLite: schema, import, salvataggio run, tutte le query
│   ├── policies.py               le politiche di riordino (classe base + 2 sottoclassi)
│   ├── simulation.py             domanda Poisson, allocazione dello spazio, motore giornaliero
│   ├── workflow.py               mette in fila i passi di ogni comando
│   ├── reporting.py              scrive i CSV, validation_report.txt e report.txt
│   └── money.py                  euro <-> centesimi interi
├── tests/                        62 test con assert (python -m tests.run_tests)
├── inventory_student_sample_files/
│   ├── config/                   storage.toml (il nostro), core.toml, e i 2 delle altre estensioni
│   ├── data/                     products.csv, historical_sales.csv
│   ├── validation/               file sbagliati di proposito, per i test
│   ├── checks/                   valori storici attesi forniti dal professore
│   ├── results/storage/          gli output consegnati
│   └── working/                  il database SQLite (creato dal programma, non in git)
├── Docs/
│   ├── Installation_And_Usage.md installazione, comandi, formati dei file
│   ├── Design_Note.md            architettura, scelte, limiti, contributi, uso dell'AI
│   ├── Note_Orale.md             appunti per l'orale
│   └── Presentation_Group_15.pdf la presentazione da 5 minuti consegnata
├── Notebooks/                    3 notebook di analisi, numerati nell'ordine di lettura (sezione 12)
├── Readme.md                     questa guida
└── requirements.txt              NumPy, l'unica dipendenza esterna
```

## 2. Architettura: chi chiama chi

Ogni modulo ha **un solo compito**. Le frecce vanno da chi importa a chi viene importato.
Solo `cli.py` sa che esiste una riga di comando; solo `database.py` scrive SQL;
`simulation.py` e `policies.py` non leggono file né database, per questo si possono testare
con dati scritti a mano.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "class": {"htmlLabels": false}} }%%
flowchart TD
    main["__main__.py"] --> cli["cli.py<br/>riga di comando"]
    cli --> workflow["workflow.py<br/>i passi di ogni comando"]
    cli --> config["config.py<br/>TOML -> Settings"]
    cli --> database
    workflow --> validation["validation.py<br/>CSV -> record + problemi"]
    workflow --> database["database.py<br/>SQLite e query"]
    workflow --> simulation["simulation.py<br/>domanda e motore NumPy"]
    workflow --> reporting["reporting.py<br/>CSV e report di testo"]
    config --> policies["policies.py<br/>politiche di riordino"]
    simulation --> policies
    config --> money["money.py<br/>euro <-> centesimi"]
    validation --> money
    reporting --> money

    classDef io fill:#e8f1fc,stroke:#257de0,color:#191919
    classDef core fill:#fdeee6,stroke:#f47230,color:#191919
    class cli,workflow,reporting,database,validation,config io
    class simulation,policies,money core
```

In blu le parti che parlano con il mondo esterno (terminale, file, database), in arancione
il calcolo puro.

I dati scorrono **in una sola direzione**:

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "class": {"htmlLabels": false}} }%%
flowchart LR
    toml[/"storage.toml"/] --> C[config] --> S[(Settings)]
    csv[/"products.csv<br/>historical_sales.csv"/] --> V[validation] --> R["ProductRecord<br/>SaleRecord"]
    R --> DB[("SQLite")]
    DB --> CAT["Catalogue<br/>+ medie storiche"]
    CAT --> D["domanda 60 x 8<br/>(Poisson, seed)"]
    D --> SIM["simulate()<br/>x 4 scenari"]
    SIM --> DB
    DB --> OUT[/"CSV + report.txt"/]
```

## 3. Cosa succede quando lanci `run`

`python -m inventory_simulator --config inventory_student_sample_files/config/storage.toml run`

```mermaid
sequenceDiagram
    autonumber
    actor U as Utente
    participant CLI as cli.main
    participant CFG as config.load_config
    participant WF as workflow
    participant VAL as validation
    participant DB as database (SQLite)
    participant SIM as simulation
    participant REP as reporting

    U->>CLI: parole della riga di comando
    CLI->>CLI: parse_arguments -> {"config", "command": "run"}
    CLI->>CFG: load_config(percorso)
    CFG-->>CLI: Settings (percorsi assoluti, centesimi, politiche)
    CLI->>DB: connect() crea le tabelle se mancano
    CLI->>WF: run_comparison(connection, settings)
    WF->>VAL: validate_inputs(products, sales, capacità)
    VAL-->>WF: record + problemi
    WF->>DB: find_conflicts + import_records (una transazione)
    WF->>REP: write_validation_report
    WF->>DB: load_catalogue_rows (media con AVG in SQL)
    WF->>SIM: generate_demand(medie, 60, seed) una volta sola
    loop 2 politiche x 2 regole = 4 scenari
        WF->>SIM: simulate(catalogo, stessa domanda, politica, limite)
        SIM-->>WF: SimulationResult (array giorni x prodotti)
        WF->>DB: save_run (dentro una transazione unica)
    end
    WF->>DB: shop_results, product_results, daily_results (GROUP BY)
    WF->>REP: write_csv x 4, build_report
    REP-->>U: file in results/storage/
    CLI-->>U: riepilogo stampato, exit code 0
```

Il punto chiave è il passo **generate_demand una volta sola**: tutti e 4 gli scenari ricevono
**la stessa domanda**, così le differenze di risultato dipendono solo dalle decisioni di riordino
e non dalla fortuna.

## 4. I file uno per uno

I link portano alla riga esatta del codice.

### `cli.py`: la porta d'ingresso

| Cosa | Dove | A cosa serve |
|---|---|---|
| `main(argv)` | [cli.py#L161](inventory_simulator/cli.py#L161) | Legge gli argomenti, carica la configurazione, apre il database, chiama il comando e trasforma ogni errore in un codice di uscita. Chiude il database in un `finally`. |
| `parse_arguments` | [cli.py#L121](inventory_simulator/cli.py#L121) | La riga di comando è una **lista** di parole (`sys.argv[1:]`). Toglie `--config FILE` e `--limit N` e restituisce un **dizionario**. |
| `take_option` | [cli.py#L105](inventory_simulator/cli.py#L105) | Trova un'opzione nella lista, prende la parola dopo e le cancella entrambe. |
| `COMMANDS` | [cli.py#L79](inventory_simulator/cli.py#L79) | Dizionario nome del comando -> funzione. Aggiungere un comando = una riga qui più la funzione. |
| `cmd_init`, `cmd_import`, `cmd_summary`, `cmd_best_sellers`, `cmd_run`, `cmd_runs` | [cli.py#L17-L77](inventory_simulator/cli.py#L17) | Una funzione per comando: chiamano `workflow` o `database` e stampano. |

### `config.py`: il file TOML

| Cosa | Dove | A cosa serve |
|---|---|---|
| `load_config` | [config.py#L68](inventory_simulator/config.py#L68) | Legge il TOML con `tomllib`, controlla sezioni, chiavi, tipi e valori, risolve i percorsi **rispetto alla cartella del TOML** e restituisce `Settings`. |
| `Settings` | [config.py#L36](inventory_simulator/config.py#L36) | `namedtuple` immutabile con tutto quello che serve: percorsi, giorni, seed, costi in centesimi, politiche, capacità, regole. |
| `SECTION_KEYS`, `POLICY_KEYS` | [config.py#L15](inventory_simulator/config.py#L15) | Le chiavi ammesse per ogni sezione. Il confronto usa **insiemi**: `expected - table.keys()` sono le chiavi mancanti, `table.keys() - expected` quelle sconosciute (un errore di battitura come `treshold` viene segnalato). |
| `_policies` | [config.py#L208](inventory_simulator/config.py#L208) | Crea `FixedQuantityPolicy` e `OrderUpToPolicy`; i controlli sui parametri stanno nelle classi stesse. |
| `_storage_settings` | [config.py#L235](inventory_simulator/config.py#L235) | Estensione B: capacità positiva, regole conosciute, almeno due diverse. |
| `ConfigError` | [config.py#L29](inventory_simulator/config.py#L29) | Eccezione che eredita da `ValueError`: la CLI la trasforma in exit code 2. |
| `settings_as_text` | [config.py#L43](inventory_simulator/config.py#L43) | La configurazione effettiva come testo, salvata con ogni simulazione (richiesto dalla traccia). |

### `validation.py`: i CSV

Non tocca il database: trasforma righe di testo in record controllati e **raccoglie tutti i
problemi** con file e numero di riga, invece di fermarsi al primo.

| Cosa | Dove | A cosa serve |
|---|---|---|
| `validate_inputs` | [validation.py#L209](inventory_simulator/validation.py#L209) | Punto d'ingresso: legge i due file, controlla il catalogo, lo stock iniziale contro la capacità, poi le vendite. Non solleva mai eccezioni per dati sbagliati: li mette in `.problems`. |
| `validate_products` | [validation.py#L108](inventory_simulator/validation.py#L108) | ID non vuoti e unici (un **insieme** `seen_ids`), prezzi positivi con al massimo 2 decimali, stock intero >= 0. |
| `validate_sales` | [validation.py#L142](inventory_simulator/validation.py#L142) | Date ISO valide, prodotto esistente, coppia (giorno, prodotto) mai ripetuta (un **dizionario** coppia -> prima riga, per dire "duplicato della riga 17"). |
| `check_history_complete` | [validation.py#L179](inventory_simulator/validation.py#L179) | Almeno 30 giorni consecutivi e una riga per **ogni** prodotto in **ogni** giorno: una riga mancante è un errore, non uno zero. |
| `ProductRecord`, `SaleRecord` | [validation.py#L23](inventory_simulator/validation.py#L23) | `namedtuple`: essendo tuple, `executemany` le inserisce direttamente in SQL. |
| `parse_count`, `parse_price`, `parse_iso_date` | [validation.py#L38](inventory_simulator/validation.py#L38) | Convertono un singolo valore o sollevano `ValueError` con un messaggio chiaro. |

### `money.py`: i soldi

| Cosa | Dove | A cosa serve |
|---|---|---|
| `to_cents` | [money.py#L10](inventory_simulator/money.py#L10) | `"1.20"` -> `120`. Divide il testo al punto decimale, **senza aritmetica float**; rifiuta `1.234`. |
| `format_eur` | [money.py#L39](inventory_simulator/money.py#L39) | `123456` -> `"1234.56"`. |

Tutti gli importi sono **centesimi interi**: le somme sono esatte e non compare mai
`5517.699999999999`. Gli euro appaiono solo nell'output.

### `database.py`: SQLite

| Cosa | Dove | A cosa serve |
|---|---|---|
| `SCHEMA` | [database.py#L15](inventory_simulator/database.py#L15) | Le 4 tabelle con chiavi primarie, chiavi esterne e `CHECK` (sezione 5). |
| `connect` | [database.py#L71](inventory_simulator/database.py#L71) | Apre il file, attiva le chiavi esterne, crea le tabelle se mancano. |
| `find_conflicts` | [database.py#L84](inventory_simulator/database.py#L84) | Prima di importare: una vendita già salvata con una quantità diversa, o una riga salvata che manca nel file, blocca l'import. |
| `import_records` | [database.py#L112](inventory_simulator/database.py#L112) | Prodotti: `UPDATE` se esistono, `INSERT` se nuovi. Vendite: salta quelle già presenti (un **insieme** di coppie), così un secondo import aggiunge 0 righe. |
| `sales_by_product`, `sales_by_category`, `best_sellers` | [database.py#L188](inventory_simulator/database.py#L188) | I riepiloghi storici richiesti: `GROUP BY`, `JOIN`, `BETWEEN ? AND ?`. |
| `load_catalogue_rows` | [database.py#L250](inventory_simulator/database.py#L250) | Prodotti con la media giornaliera calcolata da SQL (`AVG`). |
| `save_run` | [database.py#L264](inventory_simulator/database.py#L264) | Salva una simulazione e le sue 480 righe giornaliere (60 giorni x 8 prodotti). Una run con lo stesso id viene sostituita. |
| `_RESULT_COLUMNS`, `shop_results`, `product_results` | [database.py#L321](inventory_simulator/database.py#L321) | I totali delle simulazioni sono calcolati **in SQL**, non in Python: tasso di servizio, costi, risultato, stock finale, ordini in arrivo. |
| `saved_runs` | [database.py#L398](inventory_simulator/database.py#L398) | Riepilogo di tutte le run salvate (comando `runs`). |

Tutti i valori passano come parametri `?` o `:nome`, mai concatenati nella stringa SQL.

### `policies.py`: le politiche di riordino

| Cosa | Dove | A cosa serve |
|---|---|---|
| `ReplenishmentPolicy` | [policies.py#L11](inventory_simulator/policies.py#L11) | Classe base: tiene la soglia e la regola comune `needs_order` ("ordina solo se lo stock è **strettamente** sotto la soglia"). `order_quantities` solleva `NotImplementedError`. |
| `FixedQuantityPolicy` | [policies.py#L43](inventory_simulator/policies.py#L43) | Sotto soglia ordina sempre la stessa quantità: `np.where(needs_order, quantity, 0)`. |
| `OrderUpToPolicy` | [policies.py#L61](inventory_simulator/policies.py#L61) | Sotto soglia ordina quanto basta per arrivare al target: `np.where(needs_order, target - stock, 0)`. |

Le due sottoclassi cambiano **solo** quanto ordinare. Il motore chiama `policy.order_quantities(stock)`
senza sapere quale classe ha davanti: la logica giornaliera è scritta una volta sola.

### `simulation.py`: il cuore numerico

| Cosa | Dove | A cosa serve |
|---|---|---|
| `Catalogue` | [simulation.py#L17](inventory_simulator/simulation.py#L17) | I prodotti in ordine fisso: la posizione `i` è lo stesso prodotto in ogni array. Prezzi, costi, stock iniziale e medie sono array NumPy. |
| `generate_demand` | [simulation.py#L58](inventory_simulator/simulation.py#L58) | `np.random.default_rng(seed).poisson(medie, size=(giorni, prodotti))`: una matrice 60 x 8 di interi >= 0. Stesso seed, stessa matrice. |
| `allocation_priority` | [simulation.py#L71](inventory_simulator/simulation.py#L71) | L'ordine in cui i prodotti ricevono lo spazio: per codice, o per margine unitario decrescente. |
| `allocate_capacity` | [simulation.py#L90](inventory_simulator/simulation.py#L90) | Riduce gli ordini per farli stare nello spazio libero, servendo i prodotti in quell'ordine. |
| `simulate` | [simulation.py#L143](inventory_simulator/simulation.py#L143) | Il motore: un ciclo sui giorni, e dentro ogni giorno tutti i prodotti insieme con NumPy (sezione 7). |
| `SimulationResult` | [simulation.py#L104](inventory_simulator/simulation.py#L104) | Riceve le quantità e calcola i soldi **su array interi** con il broadcasting: `units_sold * price_cents` moltiplica una matrice 60 x 8 per un vettore di 8 prezzi. |

### `workflow.py`: la regia

| Cosa | Dove | A cosa serve |
|---|---|---|
| `import_inputs` | [workflow.py#L37](inventory_simulator/workflow.py#L37) | Valida, controlla i conflitti e importa in **una transazione** (`BEGIN IMMEDIATE`). Scrive sempre `validation_report.txt`; se ci sono problemi solleva `InvalidInputError` e il database non cambia. |
| `load_catalogue` | [workflow.py#L78](inventory_simulator/workflow.py#L78) | Dalle righe SQL al `Catalogue`. |
| `run_comparison` | [workflow.py#L91](inventory_simulator/workflow.py#L91) | Importa, genera **una** domanda, simula ogni politica per ogni regola, salva tutto in una transazione, esporta. L'id di una run è leggibile, ad esempio `storage-seed2026-order_up_to-product_id_ascending`. |
| `export_results` | [workflow.py#L128](inventory_simulator/workflow.py#L128) | Rilegge i risultati dal database e scrive i file, aggiungendo `gap_to_best_eur` (distanza dal migliore scenario). |

### `reporting.py`: i file di output

| Cosa | Dove | A cosa serve |
|---|---|---|
| `to_output_row` | [reporting.py#L13](inventory_simulator/reporting.py#L13) | Le colonne `_cents` diventano `_eur` con due decimali; un valore mancante diventa `n/a`. |
| `write_csv` | [reporting.py#L31](inventory_simulator/reporting.py#L31) | Scrive un CSV con `csv.DictWriter`. |
| `write_validation_report` | [reporting.py#L47](inventory_simulator/reporting.py#L47) | PASSED o FAILED, i controlli fatti, ogni problema. |
| `build_report` | [reporting.py#L81](inventory_simulator/reporting.py#L81) | `report.txt`: storico, confronto, estensione, raccomandazione, ipotesi, limiti. |
| `_recommendation` | [reporting.py#L194](inventory_simulator/reporting.py#L194) | Sceglie lo scenario migliore e avvisa se lo scarto dal secondo è sotto l'1%. |

## 5. Il database

```mermaid
erDiagram
    products ||--o{ historical_sales : "ha vendute"
    products ||--o{ daily_results : "compare in"
    simulation_runs ||--o{ daily_results : "contiene"

    products {
        TEXT product_id PK
        TEXT name
        TEXT category
        INTEGER purchase_cost_cents "CHECK > 0"
        INTEGER selling_price_cents "CHECK > 0"
        INTEGER initial_stock "CHECK >= 0"
    }
    historical_sales {
        TEXT sale_date PK
        TEXT product_id PK, FK
        INTEGER units_sold "CHECK >= 0"
    }
    simulation_runs {
        TEXT run_id PK
        TEXT scenario
        TEXT policy
        TEXT policy_parameters
        TEXT allocation_rule
        INTEGER storage_capacity
        INTEGER days
        INTEGER seed
        TEXT rng_method
        TEXT numpy_version
        TEXT effective_config
        TEXT created_at
    }
    daily_results {
        TEXT run_id PK, FK
        INTEGER day PK
        TEXT product_id PK, FK
        INTEGER stock_start
        INTEGER demand
        INTEGER units_sold
        INTEGER lost_sales "sold + lost = demand"
        INTEGER stock_end "= start - sold"
        INTEGER order_quantity
        INTEGER revenue_cents
        INTEGER cogs_cents
        INTEGER holding_cost_cents
        INTEGER ordering_cost_cents
    }
```

- La chiave primaria `(sale_date, product_id)` rende **impossibile** salvare due volte la stessa vendita.
- I `CHECK` di `daily_results` fanno verificare a SQLite le regole del modello:
  venduto + perso = domanda, e stock finale = stock iniziale − venduto.
- `simulation_runs` registra seed, metodo del generatore casuale, versione di NumPy e configurazione
  effettiva: ogni risultato è riproducibile.
- Il risultato operativo non è una colonna: lo calcolano le query come
  `revenue − cogs − holding − ordering`.

## 6. Le classi

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "class": {"htmlLabels": false}} }%%
classDiagram
    class ReplenishmentPolicy {
        +name = "base"
        +threshold: int
        +needs_order(stock) bool array
        +order_quantities(stock)* int array
        +parameters() dict
    }
    class FixedQuantityPolicy {
        +name = "fixed_quantity"
        +quantity: int
        +order_quantities(stock)
    }
    class OrderUpToPolicy {
        +name = "order_up_to"
        +target: int
        +order_quantities(stock)
    }
    class Catalogue {
        +product_ids: list
        +price_cents: array
        +cost_cents: array
        +initial_stock: array
        +mean_demand: array
        +unit_margins() array
    }
    class SimulationResult {
        +demand, stock_start, units_sold
        +stock_end, orders, lost_sales
        +revenue_cents, cogs_cents
        +holding_cost_cents, ordering_cost_cents
        +total_operating_result_cents() int
    }
    class ConfigError
    class ValueError
    class InvalidInputError {
        +problems: list
        +report_path: Path
    }

    ReplenishmentPolicy <|-- FixedQuantityPolicy
    ReplenishmentPolicy <|-- OrderUpToPolicy
    ValueError <|-- ConfigError
    Exception <|-- InvalidInputError
    SimulationResult ..> Catalogue : usa prezzi e costi
```

I record a forma fissa sono `namedtuple`, non classi: `Settings`, `ProductRecord`,
`SaleRecord`, `ValidatedInput`, `StorageLimit`, `ImportSummary`, `RunSummary`.

## 7. Un giorno di simulazione

Il ciclo è in [simulation.py#L143](inventory_simulator/simulation.py#L143). Si va giorno per giorno
perché lo stock di oggi dipende dagli ordini di ieri, ma **ogni passo tratta gli 8 prodotti insieme**
con un'operazione NumPy.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "class": {"htmlLabels": false}} }%%
flowchart TD
    A["Mattina: stock = stock + ordini di ieri<br/>stock_start[day]"] --> B["Vendite = min(domanda, stock)<br/>np.minimum(demand[day], stock)"]
    B --> C["Il resto della domanda è perso per sempre<br/>lost_sales = demand - units_sold"]
    C --> D["Sera: stock = stock - vendite<br/>giacenza pagata su questo stock"]
    D --> E["La politica decide gli ordini<br/>policy.order_quantities(stock)"]
    E --> F{"Estensione storage?"}
    F -- no --> H["Ordini confermati"]
    F -- sì --> G["spazio libero = 300 - stock della sera<br/>allocate_capacity(ordini, spazio, priorità)"]
    G --> H
    H --> I["Arrivano domattina<br/>costo fisso 1 € per prodotto ordinato"]
    I -->|giorno successivo| A
```

Con il limite, gli ordini arrivano tutti insieme la mattina dopo, prima delle vendite, quindi
devono stare accanto allo stock della sera: per questo lo spazio libero è calcolato prima di ordinare.

**Esempio reale (giorno 1, fixed quantity):** a fine giornata ci sono 222 unità, lo spazio libero
è 78, quattro prodotti chiedono 40 unità ciascuno (160). Con la regola per ID ricevono P005 (40) e
P006 (38); con la regola per margine P008 (40) e P006 (38).

## 8. Errori e codici di uscita

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "class": {"htmlLabels": false}} }%%
flowchart TD
    S["main(argv)"] --> P{"Argomenti comprensibili?"}
    P -- no: UsageError --> E2a["stampa l'uso<br/>exit 2"]
    P -- sì --> C{"TOML valido?"}
    C -- no: ConfigError --> E2b["validation_report.txt se possibile<br/>exit 2"]
    C -- sì --> R["connect() + comando"]
    R --> X{"Cosa succede?"}
    X -- tutto bene --> E0["exit 0"]
    X -- InvalidInputError --> E1a["primi 5 problemi stampati<br/>tutti nel validation_report.txt<br/>exit 1"]
    X -- ValueError --> E1b["exit 1"]
    X -- "sqlite3.Error / OSError" --> E1c["exit 1"]
    R -. sempre, anche dopo un errore .-> F["finally: connection.close()"]
```

Le eccezioni catturate sono specifiche (mai un `except` generico che nasconde gli errori).

## 9. Seguire un dato dall'input all'output

All'orale può capitare: *"segui un record dall'input all'output"*. Ecco P001 (Notebook) nel
giorno 1 dello scenario `fixed_quantity / product_id_ascending`.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "class": {"htmlLabels": false}} }%%
flowchart LR
    A["products.csv<br/>P001,Notebook,Stationery,1.20,2.50,40"] -->|"validate_products<br/>to_cents"| B["ProductRecord<br/>cost 120, price 250, stock 40"]
    B -->|import_records| C[("products")]
    H["historical_sales.csv<br/>90 righe di P001"] -->|import_records| D[("historical_sales")]
    C & D -->|"AVG(units_sold)"| E["media 8.1444"]
    E -->|"generate_demand, seed 2026"| F["domanda giorno 1 = 9"]
    F -->|simulate| G["stock 40, venduti 9<br/>sera 31, ordine 0 (31 >= 20)"]
    G -->|SimulationResult| I["ricavi 9 x 250 = 2250<br/>costo 9 x 120 = 1080<br/>giacenza 31 x 2 = 62<br/>risultato 1108 cent"]
    I -->|save_run| J[("daily_results")]
    J -->|"daily_results + to_output_row"| K["daily_simulation.csv<br/>...,40,9,9,0,31,0,22.50,10.80,11.70,0.62,0.00,11.08"]
```

L'ultima riga è identica alla prima riga di dati di
[`daily_simulation.csv`](inventory_student_sample_files/results/storage/daily_simulation.csv).
Sommando i 60 giorni di P001 con `GROUP BY` si ottiene la riga di P001 in
`product_comparison.csv` (risultato operativo 595.86 €).

## 10. I test

`python -m tests.run_tests` esegue 62 funzioni con `assert`; ognuna stampa `ok` o `FAIL`.

| File | Test | Cosa verificano |
|---|---|---|
| [test_config.py](tests/test_config.py) | 8 | Percorsi relativi al TOML, chiavi mancanti o sconosciute, tipi e valori sbagliati, estensioni non implementate, TOML rotto. |
| [test_policies.py](tests/test_policies.py) | 6 | Ordine solo **strettamente** sotto soglia, target raggiunto, soglia 0, parametri non validi, classe base non utilizzabile. |
| [test_simulation.py](tests/test_simulation.py) | 16 | Esempio di 4 giorni **calcolato a mano** (6,10 € e 5,90 €), conservazione dello stock, stock mai negativo, ordini che arrivano il giorno dopo, riproducibilità con il seed, regole di allocazione, capacità rispettata ogni giorno, **caso limite 300 sì / 301 no**. |
| [test_validation.py](tests/test_validation.py) | 15 | Ogni file sbagliato del professore rifiutato per il motivo giusto, 30 giorni sì e 29 no, buchi nello storico, righe malformate con il numero di riga, storico tutto a zero ammesso. |
| [test_database_and_workflow.py](tests/test_database_and_workflow.py) | 17 | Doppio import che non aggiunge niente, import in conflitto rifiutato senza modifiche, vincoli dello schema, riepiloghi SQL, totali SQL uguali a quelli NumPy, stessa domanda per ogni politica, output completi e riproducibili, codici di uscita. |

Gli helper comuni (file temporanei, configurazioni di prova, `must_raise`) sono in
[tests/support.py](tests/support.py).

## 11. Concetti del corso: dove sono

| Concetto | Dove si vede |
|---|---|
| **Liste** | La riga di comando (`sys.argv[1:]`), l'ordine fisso dei prodotti, gli elenchi di problemi. |
| **Dizionari** | `COMMANDS` nome -> funzione, gli argomenti, la prima riga di ogni coppia (giorno, prodotto), le quantità salvate quando si cercano conflitti. |
| **Insiemi** | ID già visti, coppie già importate, chiavi TOML mancanti o sconosciute (`expected - keys`). |
| **Tuple e namedtuple** | `Settings`, `ProductRecord`, `SaleRecord`, `StorageLimit`: record immutabili. |
| **Classi ed ereditarietà** | `ReplenishmentPolicy` -> `FixedQuantityPolicy`, `OrderUpToPolicy`; `ConfigError(ValueError)`. |
| **Eccezioni** | `ConfigError`, `UsageError`, `InvalidInputError`, `NotImplementedError` nella classe base, `try/except/else/finally`. |
| **File e pathlib** | `Path`, `csv`, `tomllib`, `with open(...)`. |
| **SQL** | Chiavi primarie ed esterne, `CHECK`, `JOIN`, `GROUP BY`, `BETWEEN`, `CASE WHEN`, parametri `?`, transazioni. |
| **NumPy** | `default_rng().poisson`, `np.minimum`, `np.where`, broadcasting `(60, 8) * (8,)`, `.sum(axis=...)`. |
| **Test con assert** | Tutta la cartella `tests/`. |

## 12. Notebook e note per l'orale

Sono nella cartella `Notebooks/` e si possono aprire da lì o da `Submission/`: la prima cella
si sposta da sola nella cartella del progetto. Richiedono anche matplotlib (`pip install matplotlib jupyter`).
Non fanno parte del programma e non modificano database né risultati.

| File | Cosa mostra |
|---|---|
| [1_Trend_Vendite.ipynb](Notebooks/1_Trend_Vendite.ipynb) | Le vendite dei 90 giorni prodotto per prodotto, con media mobile e tendenza, e in rosso la domanda simulata consegnata per i 60 giorni dopo. |
| [2_Pnl_Simulazioni.ipynb](Notebooks/2_Pnl_Simulazioni.ipynb) | Il risultato operativo cumulato giorno per giorno nei 4 scenari e i giorni in cui si perdono vendite. |
| [3_Estensione_Storage.ipynb](Notebooks/3_Estensione_Storage.ipynb) | L'estensione B passo per passo con il codice vero: allocazione a mano, giorno 1, effetto della capacità, verifica su 100 seed, regole alternative. |
| [Note_Orale.md](Docs/Note_Orale.md) | Miglioramenti possibili e perché il limite di 300 aumenta il risultato. |

## 13. Ordine di lettura consigliato

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "class": {"htmlLabels": false}} }%%
flowchart LR
    m["1. money.py<br/>(43 righe)"] --> p["2. policies.py<br/>(79)"] --> s["3. simulation.py<br/>(200)"] --> c["4. config.py<br/>(249)"] --> v["5. validation.py<br/>(237)"] --> d["6. database.py<br/>(413)"] --> w["7. workflow.py<br/>(163)"] --> r["8. reporting.py<br/>(223)"] --> l["9. cli.py<br/>(213)"]
```

Si parte dai pezzi piccoli e senza dipendenze, si arriva al cuore numerico, poi a come ci
arrivano i dati e a come escono. Per ogni file conviene leggere anche il test corrispondente:
mostra con esempi concreti cosa ci si aspetta da ogni funzione. Per vederlo funzionare dal vivo,
segui la demo in [Installation_And_Usage.md](Docs/Installation_And_Usage.md).
