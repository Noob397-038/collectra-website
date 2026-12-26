# Collectra

**Marketing site for Collectra, a concept for agentic back-office automation aimed at Bangladeshi SMEs. The first product, ARCollect, chases overdue invoices automatically.**

> **Concept project.** ARCollect was built and tested end to end on **demo data** in May 2026. Customer names and amounts in the screenshots are demo data. The business is a concept, not a live service.

## ARCollect

An accounts-receivable follow-up workflow built in **n8n**:

- Gmail reminders on **day 7, 14 and 21** after the due date
- Google Sheets updated as the system of record
- A **payment-received webhook** that stops reminders and handles partial payments
- **Telegram alert** when a payment lands
- A **weekly aging report** emailed to finance

Positioned as a SaaS concept for pharma and FMCG distributors. Planned additions: WhatsApp reminders and generated documents.

![ARCollect reminder workflow in n8n](docs/arcollect-reminder-workflow.webp)

![ARCollect weekly aging report workflow](docs/arcollect-aging-report-workflow.webp)

## About this repo

The product site: a landing page plus one page for each product in the suite.

| Page | Product |
|---|---|
| `index.html` | Collectra overview |
| `arcollect.html` | ARCollect, receivables follow-up (built and tested on demo data) |
| `procurebot.html` | ProcureBot, procurement (concept) |
| `stocksentinel.html` | StockSentinel, inventory (concept) |
| `vendorscore.html` | VendorScore, supplier scoring (concept) |
| `thankyou.html` | Form confirmation |

## Tech

Plain HTML, CSS and JavaScript. Backend flows run in n8n (not in this repo).

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

**Live demo:** https://noob397-038.github.io/collectra-website/ (turn on GitHub Pages: Settings, Pages, Deploy from branch, `main` / root).

## Status

Concept. ARCollect workflows verified on demo data.

## Author

Syed Hasibul Alam Siam. Supply chain management graduate focused on AI and automation. [Portfolio](https://noob397-038.github.io/Hasibul_Alam_Siam/)

&copy; 2026 Syed Hasibul Alam Siam
