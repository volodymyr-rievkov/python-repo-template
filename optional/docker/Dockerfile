# Python version: CI passes the value from .python-version; this default is the fallback.
ARG PYTHON_VERSION=3.13
FROM python:${PYTHON_VERSION}-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

# Run as a non-root user.
RUN useradd --create-home app
USER app
WORKDIR /home/app

ENV UV_COMPILE_BYTECODE=1 \
    PATH="/home/app/.venv/bin:$PATH"

# Dependencies first, for layer caching. README.md is needed by the project metadata.
COPY --chown=app pyproject.toml uv.lock README.md ./
RUN uv sync --locked --no-dev --no-install-project

COPY --chown=app src ./src
RUN uv sync --locked --no-dev

# Port the app listens on; override at run time with `-e PORT=...`.
ENV PORT=8000
EXPOSE 8000
# Entrypoint: runs `python -m <package>`. Replace it for a server, e.g. uvicorn.
CMD ["python", "-m", "{{PACKAGE_NAME}}"]
