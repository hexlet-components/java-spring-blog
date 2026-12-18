<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=java-spring-blog">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# java-spring-blog

[![CI](https://github.com/hexlet-components/java-spring-blog/actions/workflows/build.yml/badge.svg)](https://github.com/hexlet-components/java-spring-blog/actions/workflows/build.yml)
[![Check](https://github.com/hexlet-components/java-spring-blog/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/java-spring-blog/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=java-spring-blog), образовательного проекта.

## Required

- Caddy
- Docker, for PostgreSQL in the `prod` profile

## Sources

- <https://www.danvega.dev/blog/2022/09/06/spring-security-jwt/>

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
