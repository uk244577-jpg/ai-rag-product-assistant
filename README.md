# Automated Multi-Source CRM & Invoicing Engine

A Node.js automation system that fetches client and order data from multiple sources, processes it through a business logic pipeline, generates invoices, and produces a professional HTML report — all without any manual intervention.

## What It Does

- Fetches client and order data **simultaneously** from two separate APIs using `Promise.all`
- Filters, maps, and transforms raw data into structured invoice records
- Applies **real invoicing logic** — subtotal calculation, 10% tax, VIP tier discounts, and payment status classification
- Exports clean data to `final-invoice.json`
- Generates a **professional HTML report** with summary cards and a fully styled invoice table

## Business Logic

| Rule | Detail |
|---|---|
| Base Rate | $75 per order |
| Tier Classification | Orders > $300 → VIP, otherwise STANDARD |
| VIP Discount | 15% off subtotal |
| Tax Rate | 10% on subtotal |
| Payment Status | HIGH VALUE (>$500), STANDARD (>$200), LOW VALUE (<$200) |
| Due Date | Net 30 days from invoice generation |

## Tech Stack

- **Node.js** — runtime
- **Axios** — parallel API requests
- **fs** — file system output
- **HTML/CSS** — report generation

## How To Run

```bash
# Install dependencies
npm install axios

# Step 1 — Run the CRM engine (generates final-invoice.json)
node CRMEngine.js

# Step 2 — Generate the HTML report (generates invoice-report.html)
node generateReport.js
```

Then open `invoice-report.html` in your browser to view the report.

## Output Preview

The HTML report includes:
- Total revenue across all clients
- VIP client count
- High value account count
- Full invoice breakdown table with color-coded tiers and payment statuses

## Project Structure

```
├── CRMEngine.js          # Main automation engine
├── generateReport.js     # HTML report generator
├── final-invoice.json    # Generated invoice data
└── invoice-report.html   # Generated visual report
```
