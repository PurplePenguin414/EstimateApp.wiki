
See `SECURITY.md` in the repository for how to report a problem.

- Password login (bcrypt) with a session cookie; use HTTPS.
- QuickBooks OAuth tokens are stored by the app and refreshed automatically. Protect the data folder and backups.
- The app holds customer names, estimates and invoice data.
- Disconnecting QuickBooks is handled by a webhook route required by Intuit.
- Never commit `.env`.
