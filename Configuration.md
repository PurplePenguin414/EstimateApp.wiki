
See `.env.example` for the full list. In general:

| Setting | Purpose |
|---|---|
| `SESSION_SECRET` | Signs the login cookie |
| Password hash | bcrypt hash of the login password (escape `$` as `$$`) |
| QuickBooks client ID and secret | From your Intuit developer app |
| QuickBooks redirect URL | Must match the one registered with Intuit |

Business details and the invoice disclaimers are edited inside the app under business settings, not in `.env`.
