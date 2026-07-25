# Slowly Changing Dimensions - Interactive Blueprint

An interactive, click-to-simulate explainer for Slowly Changing Dimension (SCD) Types 1–4, built as a single-file React artifact.

## What it does

- Explains what an SCD is and when you need to think about it at all.
- Four tabs - one per SCD type - each with:
  - A plain-language breakdown: **what happens**, **when to use it**, **tradeoff**.
  - A live `dim_customer` table simulation.
  - An **Apply change** button that triggers the same event (*Alice moves from Lisbon to Porto*) and shows exactly how that type stores it — overwritten in place, split into old/new rows, tucked into a previous-value column, or pushed into a separate history table.
  - A **Reset** button to replay it.



## Files


| File                | Purpose                                                                        |
| ------------------- | ------------------------------------------------------------------------------ |
| `scd-blueprint.jsx` | The React component. Self-contained — styles, data, and logic all in one file. |




## Running it

This is a plain React component (default export), styled with Tailwind utility classes and using `lucide-react` for icons. To run it outside of Claude:

1. Drop `scd-blueprint.jsx` into any React + Tailwind project (Vite, Next.js, etc.).
2. Install the one dependency: `npm install lucide-react`.
3. Import and render `<SCDBlueprint />`.
4. Make sure Tailwind is scanning the file (add it to your `content`/`tailwind.config` paths).

No other setup, backend, or API calls required — all state is local (`useState`), nothing persists between sessions.

## Design notes

- **Theme**: engineering-blueprint aesthetic — navy grid background, cyan rules, amber "redline" highlights for changed values, corner registration marks, monospace type (IBM Plex Mono) for data/labels and IBM Plex Sans for body copy.
- **Responsive tables**: below the `sm` breakpoint, every table renders as stacked label/value cards instead of a wide table, so nothing depends on horizontal scrolling (mobile browsers hide scrollbars, which made a scroll-based approach unreliable). At `sm` and above, the same data renders as a conventional table.
- **Data model**: each SCD type's demo builds a small `columns` + `rows` structure and hands it to a shared `RecordTable` component, so table and mobile-card rendering stay in sync automatically.



## Extending it

- To simulate a different change, edit the `action` strings in `COPY` and the row-building logic inside `Type1Demo`–`Type4Demo`.
- To add a fifth SCD type (e.g. Type 6 / hybrid), add an entry to `TABS`, `COPY`, and `DEMOS`, plus a new `TypeNDemo` component following the existing pattern.

