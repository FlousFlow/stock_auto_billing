# Odoo 20 Engineering Log

## 2026-12-02 — Respect credit note classification

- **Module:** `stock_auto_billing` 20.0.6.0.4.
- **Change:** When the optional `ff_credit_note_type` addon is installed, new direct customer credit notes classified as price discounts no longer invoke the automatic stock-return flow. Product returns continue to use that flow when the company setting is enabled. Unclassified historical records and installations without the optional addon retain prior behavior.
- **Compatibility:** The field is read with `getattr`, so this addon remains installable and usable without the classification addon.
- **Verification:** The addon was upgraded on Health Jewel; its classification addon is installed; the account form and search filters were verified in the browser. The Odoo service is active and `/web/login` returned HTTP 200. Automated tests were not run.

## 2026-12-03 — Direct vendor credit note stock returns

- **Module:** `stock_auto_billing`, upgraded from `20.0.6.0.4` to `20.0.6.0.5`.
- **Evidence:** Direct customer credit notes had a stock-return hook; vendor handling covered stock-return-to-credit-note and Reverse-and-Modify replacement bills. A posted vendor credit note on Health Jewel training was linked to a purchase line; its product is lot-tracked.
- **Change:** Add a per-company option for direct vendor product credit notes. Create an idempotent return linked to the credit note and allocate quantities only from completed receipts, subtracting completed and pending returns. Untracked transfers validate only when fully reservable. Tracked transfers remain confirmed for staff to select the physically returned lots and validate.
- **Safety:** Do not infer a lot from accounting quantity or rewrite posted accounting entries. The new option defaults off to avoid changing production behavior during module upgrade.
- **Validation:** Static Python/manifest/XML/translation checks passed; training module upgrade succeeded and the training service returned HTTP 200. Automated tests were not run.
