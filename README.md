# Slowly Changing Dimensions — Interactive Blueprint

An interactive, click-to-simulate explainer for Slowly Changing Dimension (SCD) Types 1–4, built as a single-file React artifact.

## What it does

- Explains what an SCD is and when you need to think about it at all.
- Four tabs — one per SCD type — each with:
  - A plain-language breakdown: **what happens**, **when to use it**, **tradeoff**.
  - A live `dim_customer` table simulation.
  - An **Apply change** button that triggers the same event (*Alice moves from Lisbon to Porto*) and shows exactly how that type stores it — overwritten in place, split into old/new rows, tucked into a previous-value column, or pushed into a separate history table.
  - A **Reset** button to replay it.

## Local development

```bash
npm install
npm run dev
```

Opens at `http://localhost:5173`