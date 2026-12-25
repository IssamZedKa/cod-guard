# COD Guard

**Live demo:** https://issamzedka.github.io/cod-guard/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Cash-on-delivery stores lose money shipping fake orders that get refused at the door.

## Solution

Free tool: checks an order for fake-order risk signals and generates a WhatsApp confirmation message before shipping. EN/FR/AR, for Shopify and WordPress/WooCommerce stores.

## Features

- Fake-order risk checker
- WhatsApp confirmation message generator
- English, French and Arabic
- Works alongside Shopify and WordPress/WooCommerce

## How it works

1. Order details entered
2. Risk score and reasons shown
3. Confirmation message sent on WhatsApp before shipping

## Tech stack

HTML, CSS, JavaScript (static tool, runs in the browser)

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
