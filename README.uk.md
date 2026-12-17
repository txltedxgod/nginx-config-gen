# nginx-config-gen

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/nginx-config-gen/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/nginx-config-gen/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

CLI-генератор на Click і Jinja2 (`nginx-gen`), який створює конфігурації Nginx `server {}` та Caddyfile із валідованих через Pydantic v2 YAML-специфікацій.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
example.spec.yaml
nginx_gen/ (cli.py, generator.py, schema.py, templates)
pyproject.toml
requirements.txt
tests/ (test_generator.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt && pip install -e .
nginx-gen generate -f example.spec.yaml -o app.conf
```

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
