# Setup — COD Guard

## Run the demo

```bash
git clone https://github.com/IssamZedKa/cod-guard.git
cd cod-guard
python3 -m http.server 8000
```

Open http://localhost:8000 — no build step, no dependencies.

## Production setup (client deployment)

1. Connect the store platform (Shopify or WordPress/WooCommerce) with the
   client's own account.
2. Connect WhatsApp Business API and/or email with the client's credentials.
3. Import/adapt the n8n workflow for this flow and map fields (order, lead,
   ticket) to the client's CRM or Google Sheet.
4. Test end-to-end with a sample order/lead before going live.
5. Hand over: client keeps full control of accounts and data.

Placeholder credentials only are referenced in this repository. Never commit
real API keys, tokens or customer data.
