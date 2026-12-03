# Carrier-Payload ETL

A data engineering pipeline for preparing and checking carrier–payload experiment records.

## Code availability

Development is ongoing. Only authorized collaborators can view or download the source code and related files. The file tree below lists the project folders and file names.

## Project files

```text
carrier-payload-etl/
├── README.md [public]
├── .github/
│   └── workflows/
│       └── ci.yml [private]
├── assets/
│   ├── architecture.svg [private]
│   └── hero.png [private]
├── config/
│   ├── carrier_aliases.json [private]
│   └── endpoint_map.json [private]
├── data/
│   ├── processed/
│   │   ├── .gitkeep [private]
│   │   ├── delivery_records.csv [private]
│   │   ├── quality_report.json [private]
│   │   └── rejected_records.csv [private]
│   └── raw/
│       └── demo_delivery_records.csv [private]
├── docs/
│   └── DATA_CONTRACT.md [private]
├── reports/
│   └── .gitkeep [private]
├── scripts/
│   └── run_demo.py [private]
├── src/
│   └── carrier_payload_etl/
│       ├── __init__.py [private]
│       ├── cli.py [private]
│       └── pipeline.py [private]
├── tests/
│   └── test_pipeline.py [private]
├── .gitignore [private]
├── LICENSE [private]
└── pyproject.toml [private]
```
