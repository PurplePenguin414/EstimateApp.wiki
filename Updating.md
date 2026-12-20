
```
git pull
docker compose build && docker compose up -d
```

On hosts with the old `docker-compose` v1.29.2, use `docker-compose`, and see the recreate bug below. Data lives in the bind-mounted `./data` folder, so rebuilding the container does not touch it. A database migration should always be tested against a copy of the real, deployed schema first.
