# nginx-config-gen

[English](README.md) · [Українська](README.uk.md)

Click CLI and Jinja2 generator (`nginx-gen`) that renders Nginx `server {}` blocks and Caddyfiles from Pydantic v2 validated YAML specifications.

---

## Quick Start

```bash
pip install -r requirements.txt
pip install -e .
nginx-gen generate -f example.spec.yaml -o app.conf
```

## Testing & Linting

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
