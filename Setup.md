
1. Clone the repository.
2. `cp -n .env.example .env` and fill it in (see [[Configuration]]).
3. Start it:
   - Docker Compose v2: `docker compose up -d --build`
   - Old hyphenated `docker-compose` v1.29.2: `docker-compose up -d --build`, and see [[Troubleshooting]] for its recreate bug.
4. Put it behind HTTPS and open it.

# Node version

The base image must be **Node 22 or newer**. `better-sqlite3` requires it.

# The bcrypt hash

Generate the hash and write it into `.env` in one command, with no copy and paste, so no stray whitespace gets in. Escape `$` as `$$` for Docker Compose.
