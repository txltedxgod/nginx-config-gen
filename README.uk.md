# nginx-config-gen

[English](README.md) · [Українська](README.uk.md)

CLI-генератор на Click і Jinja2 (`nginx-gen`), який створює конфігурації Nginx `server {}` та Caddyfile із валідованих через Pydantic v2 YAML-специфікацій.

---

## Швидкий старт

```bash
pip install -r requirements.txt
pip install -e .
nginx-gen generate -f example.spec.yaml -o app.conf
```

## Тестування та лінтинг

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
