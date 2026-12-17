# Cash Control

Cash Control is an offline cash-control app for a small retail business. It records each store's daily closing, tracks employee loans, and produces a monthly report.

This is a portfolio demo. All data in it is fictional.

## How to open it

1. Download `cash-control.html`.
2. Open it in Google Chrome on a desktop or laptop. It is a single file: no installation, no server and no internet connection are needed.
3. To save changes in the browser and get daily backup downloads, click **Use browser with backups** and confirm. You can also connect a data file with **Open data file** or **Create data file** (Chrome's file access feature).

The demo loads its sample data the first time it is opened. Changes are kept in the browser's local storage for that file.

## What it does

- **Daily Closing**: record a store's closing for a date: total sales, last invoice number, optional wholesale invoice, expenses by category, customer transfers by receiving bank account, the deposit made, and notes. A day can be marked as having no activity.
- **Calculated cash**: shown live as *sales − expenses − customer transfers − employee loans paid from cash* for that store and day, with the difference between the deposit and the calculated cash.
- **Multiple stores**: add stores and keep a separate closing per store and day.
- **History**: browse and reopen saved closings, filter by store, month or flagged closings, edit a deposit directly in the table, and see monthly totals per store. Closings can be flagged for review with a note, and flag changes are logged.
- **Delete a day**: remove one store's closing and the related loan records for a date. A backup is downloaded first so the deletion can be undone by restoring it.
- **Employees and loans**: keep an employee list, record loans paid from cash or from the bank, record repayments or salary deductions, void loans or repayments with a reason, and see outstanding balances. A review screen helps spot possible duplicate employees and merge them.
- **Monthly Report**: a printable monthly report per store or for all stores, with a consolidated summary, expenses by category, transfers by account, flagged closings, loans and repayments, outstanding balances, and a day-by-day table. **Download PDF** opens the browser's print dialog, where you can save it as a PDF.
- **Backups**: download a JSON backup of all records and restore from a backup file.
- **Settings**: set the business name shown on the report, and manage stores, bank accounts and expense categories.

## Data and currency

- Amounts are in Dominican pesos and shown as `RD$`, with English number formatting (for example `RD$ 20,270.00`).
- Dates are shown in English (for example `December 17, 2026`).
- The sample data includes three closings (today, July 3, 2026 and July 2, 2026), two fictional employees, and two fictional loans dated July 3, 2026. The business name is "Example Store" and the store is "Santo Domingo".

## Files

- `cash-control.html`: the app with the fictional demo data.
- `cash-control-guide.pdf`: English user guide, with screenshots of the fictional demo.
