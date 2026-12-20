# Invoices and Cost Calculator

## Invoices

Two separate branded PDFs per project: a materials invoice due upfront, and a labor-plus-remaining-balance invoice due net-30 after completion.

## Internal cost and profit calculator

Per project, separate from anything a customer sees:

- your own material costs
- 1099 worker hours multiplied by their rate
- outputs: gross profit, a **30% tax set-aside**, net profit, and net profit as a percentage of revenue

None of this ever appears on a customer document.

## PDF rendering lessons

Each was verified with an actual rendered PDF, not just a code read:

- Long line-item descriptions overlapped the next row because row height was fixed. Height is now measured from the wrapped text with `heightOfString`.
- Centered or left-aligned titles were positioned relative to wherever the PDF cursor happened to be left by an earlier call. Always give an explicit x-coordinate.
