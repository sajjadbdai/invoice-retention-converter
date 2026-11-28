# Invoice Retention Converter

**Live site:** https://sajjadbdai.github.io/invoice-retention-converter/

A free browser tool. It converts invoices that show **Deduction (retention + VAT)** into the correct format, which shows **(Less) Retention** on its own line and recalculates VAT on the net amount.

- Output order: Gross Amount → (Less) Retention → Taxable Amount → VALUE ADDED TAX → Total Amount
- Rule: if VAT > 0%, Retention = Deduction ÷ (1 + VAT%). If VAT = 0%, Retention = the full Deduction.
- Works with multi-page PDFs. The original layout and fonts are kept.
- **Privacy:** your PDF is processed entirely in your browser and is never uploaded anywhere.

Built with [PDF.js](https://mozilla.github.io/pdf.js/) and [jsPDF](https://github.com/parallax/jsPDF).

Made by [Mohammed Sajjad](https://www.sajjadbd.com).
