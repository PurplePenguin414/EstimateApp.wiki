
A fallback for when the QuickBooks API is not available to you.

# How it works

1. Upload a QuickBooks-exported estimate PDF.
2. The app extracts the line items and shows them in an **editable review table**.
3. If the extracted total does not match the PDF's own stated total, a **warning banner** appears.
4. **Nothing is saved until you confirm.**

# Why it is built this way

Parsing a PDF was first advised against for accuracy reasons. Retyping every line by hand was judged enough friction that the app would not get used. The compromise is the review table with the total check, so any parse error is visible before it reaches an invoice.

# Tested against a real estimate

A real estimate with 11 line items parsed correctly: a multi-line product name, a $0 disclaimer line correctly excluded, labor classified separately from materials, and the extracted total matching the PDF's stated total to the penny. It then produced correctly split invoices.
