ARG PYTHON_VERSION={{PYTHON_VERSION}}
FROM python:${PYTHON_VERSION}-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

# Run as a non-root user (uid 1000).
RUN useradd --create-home --uid 1000 app
USER app
WORKDIR /home/app

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    PATH="/home/app/.venv/bin:$PATH"

# Dependencies first, for layer caching. README.md is needed by the project metadata.
COPY --chown=app pyproject.toml uv.lock README.md ./
RUN uv sync --locked --no-dev --no-install-project

COPY --chown=app src ./src
RUN uv sync --locked --no-dev

# Adjust to the port the app listens on.
EXPOSE 8000
# Replace with the real entrypoint, e.g. ["uvicorn", "{{PACKAGE_NAME}}.main:app", "--host", "0.0.0.0", "--port", "8000"]
CMD ["python", "-m", "{{PACKAGE_NAME}}"]
