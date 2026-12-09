# Olist Analytics mock dashboard

## Run locally
Open a terminal in the `web` directory and run:

```bash
python -m http.server 8000
```

Then open http://localhost:8000

Do not open `index.html` directly with `file://`: browsers commonly block `fetch()` requests to local JSON files.

## Routes
- `#/` — Overview
- `#/sales` — Monthly sales
- `#/customers` — Customer list
- `#/customers/CUST-1001` — Customer detail
- `#/orders/ORD-5001` — Order detail
- `#/delivery` — Delivery tracking
- `#/payments` — Payments
- `#/pipeline` — Sales pipeline

All data is synthetic and stored in `web/mock/*.json`. IDs are linked across customer, order, delivery and payment files.
