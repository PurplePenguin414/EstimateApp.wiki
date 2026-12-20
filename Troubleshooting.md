
# Container crash-loops with no visible error

`better-sqlite3` needs Node 22 or newer, and the image shipped Node 20. The Alpine/musl theory tried first was wrong. Use a Node 22 base image.

# `KeyError: 'ContainerConfig'` on old docker-compose (v1.29.2)

When it recreates a container it renames the old one to `<hash>_<name>`, and a leftover hash-prefixed container from an earlier failed run breaks every later recreate. Remove all matching containers, then start from the already-built image:

```
docker rm -f $(docker ps -aq --filter name=nextwave-estimator)
docker-compose up -d
```

Use your own container name.

# `docker compose up` says "unknown shorthand flag: 'd'"

You have the old hyphenated tool. Use `docker-compose`.

# Description text overlaps rows, or titles are misaligned

See [[Invoices and Cost Calculator|Invoices-and-Cost-Calculator]]: measure heights and always give explicit x-coordinates.

# A new route returns JSON instead of a PDF

Express matched an older, more generic route registered earlier. Register specific routes first.

# Leads calls redirect to the login page instead of returning 401

Inside a mounted router, `req.path` is relative, so a check for `/api/` never matches. The Leads router has its own 401 guard.

# Password hash does not work

Whitespace in the hash. Generate and write it in one command.

# Native popups

A few places still use browser `alert()` and `confirm()` (for example "Connect QuickBooks first"). The Leads tab avoids them.
