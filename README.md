# LED Configurator — Prototype (Next.js)

A minimal, working prototype to configure LED screens from products and pricing rules stored in CSV files.

## Quick start
```bash
# 1) Install
npm install

# 2) Run dev
npm run dev
# open http://localhost:3000/configurator
```

## Data
CSV files live in `/data`. You can replace them with your exports from Excel or use the script below.

- `data/products.csv`
- `data/price_rules.csv`
- `data/options.csv`
- `data/option_rules.csv`
- `data/shapes.csv`

## Import from Excel
Use the Python script to convert your Excel to CSVs (adjust mapping in `config/mapping.yaml`):
```bash
python3 scripts/import_excel_to_csv.py --excel ./Technical_Proposal.xlsx --out ./data
```

## SQL schema
A PostgreSQL schema is provided in `/sql/schema.sql` if you want to move to a database.
This prototype reads CSVs directly for simplicity.

## PDF
For a production PDF, add Puppeteer to `package.json` and implement `/pages/api/export/pdf.ts`.
This prototype focuses on configuration and pricing logic first.
