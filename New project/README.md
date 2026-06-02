# SpendShield AI

SpendShield AI is a company-facing invoice risk review app that detects hidden money leaks before vendor payments are approved.

Live app: https://spendshield-ai-beta.vercel.app

## Run Locally

```bash
npm start
```

Then open `http://localhost:4173/`.

## Use Real Company Invoice Data

Click `CSV template` in the app to download the invoice format, or upload an existing company invoice export as CSV.

The importer accepts common column names, including:

- vendor, vendor name, supplier, supplier name
- invoiceNo, invoice no, invoice number, bill no
- poNo, PO number, purchase order
- amount, total amount, invoice amount, bill amount
- qty, quantity
- unitPrice, unit price, rate
- taxRate, GST rate
- bankId, bank account

## Deploy Publicly

```bash
npx.cmd vercel login
npm run deploy
```

After login, Vercel will return a public URL. Use a name like `spendshield-ai.vercel.app`, or connect a custom domain such as `spendshield.ai`.

## Business Pitch

SpendShield AI helps finance and procurement teams detect duplicate invoices, overbilling, suspicious vendors, and purchase order mismatches before money leaves the business.
