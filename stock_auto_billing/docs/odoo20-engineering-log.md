# Odoo 20 Engineering Log

## 2026-12-02 — Respect credit note classification

- **Module:** `stock_auto_billing` 20.0.6.0.4.
- **Change:** When the optional `ff_credit_note_type` addon is installed, new direct customer credit notes classified as price discounts no longer invoke the automatic stock-return flow. Product returns continue to use that flow when the company setting is enabled. Unclassified historical records and installations without the optional addon retain prior behavior.
- **Compatibility:** The field is read with `getattr`, so this addon remains installable and usable without the classification addon.
- **Verification:** The addon was upgraded on Health Jewel; its classification addon is installed; the account form and search filters were verified in the browser. The Odoo service is active and `/web/login` returned HTTP 200. Automated tests were not run.
