# java-spring-blog

## Required

- Caddy
- Docker, for PostgreSQL in the `prod` profile

## Sources

- <https://www.danvega.dev/blog/2022/09/06/spring-security-jwt/>

![build](https://github.com/hexlet-components/java-spring-blog/workflows/Build/badge.svg)

## Tools

- [spotless](https://github.com/diffplug/spotless)

## Development

```bash
make setup

make dev
# https://localhost
# username: hexlet@example.com
# password: qwerty

make test
```

The `dev` profile and the tests use in-memory H2. The `prod` profile connects to PostgreSQL:

```bash
docker compose -f docker/postgresql.yml up -d
make start-prod
```

Connection settings come from `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD`, the defaults match `docker/postgresql.yml`. Flyway creates the schema from `src/main/resources/db/migration` in both profiles, and Hibernate only validates the models against it.

---

[![Hexlet Ltd. logo](https://raw.githubusercontent.com/Hexlet/assets/master/images/hexlet_logo128.png)](https://hexlet.io?utm_source=github&utm_medium=link&utm_campaign=java-spring-blog)

This repository is created and maintained by the team and the community of Hexlet, an educational project. [Read more about Hexlet](https://hexlet.io?utm_source=github&utm_medium=link&utm_campaign=java-spring-blog).
