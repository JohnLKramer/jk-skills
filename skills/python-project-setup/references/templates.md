# Templates

## uv workspace layout

```toml
# pyproject.toml at the workspace root
[tool.uv.workspace]
members = ["packages/*"]
```

```text
my_project/
├── pyproject.toml          # [tool.uv.workspace]
├── uv.lock                 # one shared lockfile for the whole workspace
└── packages/
    ├── my_project_client/
    │   ├── pyproject.toml
    │   └── src/my_project_client/
    └── my_project_server/
        ├── pyproject.toml
        └── src/my_project_server/
```

Each member is its own `pyproject.toml` + `src/` layout; the workspace root holds one shared `uv.lock` across all members.

## PEP 723 one-off script

```python
# /// script
# dependencies = [
#   "requests",
# ]
# ///

import requests

def main():
    print(requests.get("https://api.github.com").json())

if __name__ == "__main__":
    main()
```

## Multi-stage Dockerfile

```dockerfile
FROM python:3.12-slim AS build
RUN pip install uv
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --compile-bytecode --no-install-project
COPY src/ src/
RUN uv sync --frozen --compile-bytecode

FROM python:3.12-slim
RUN useradd --create-home appuser
WORKDIR /app
COPY --from=build /app/.venv .venv
COPY --from=build /app/src src
USER appuser
ENV PATH="/app/.venv/bin:$PATH"
CMD ["python", "-m", "my_project.main"]
```
