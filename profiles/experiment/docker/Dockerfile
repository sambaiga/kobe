# syntax=docker/dockerfile:1
# A small runtime image: dependencies in a cached layer, then the package, then only the virtual environment is
# copied into a slim image that runs as a non-root user. Data is mounted read-only and results are written to a
# mounted folder, so neither is baked into the image. Build from the project root:
#   docker build -f docker/Dockerfile -t sample-project .

FROM python:3.12-slim AS build
COPY --from=ghcr.io/astral-sh/uv:0.11.10 /uv /usr/local/bin/uv
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
# private-dependency-git
WORKDIR /app

# A private git dependency is fetched with a token passed as a build secret, never as a build argument:
#   make docker-build DOCKER_FLAGS="--secret id=token,env=YOUR_TOKEN_VARIABLE"
# Dependencies first: this layer is rebuilt only when pyproject.toml or uv.lock change.
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    --mount=type=secret,id=token \
    if [ -s /run/secrets/token ]; then \
        export GIT_CONFIG_COUNT=1 GIT_CONFIG_VALUE_0="https://github.com/" \
            GIT_CONFIG_KEY_0="url.https://x-access-token:$(cat /run/secrets/token)@github.com/.insteadOf"; \
    fi; \
    uv sync --locked --no-dev --no-install-project

COPY pyproject.toml uv.lock README.md ./
COPY sample_package ./sample_package
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=secret,id=token \
    if [ -s /run/secrets/token ]; then \
        export GIT_CONFIG_COUNT=1 GIT_CONFIG_VALUE_0="https://github.com/" \
            GIT_CONFIG_KEY_0="url.https://x-access-token:$(cat /run/secrets/token)@github.com/.insteadOf"; \
    fi; \
    uv sync --locked --no-dev --no-editable

FROM python:3.12-slim
ENV PATH="/app/.venv/bin:$PATH" PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
RUN useradd --system --create-home --uid 10001 app \
    && mkdir -p /app/results && chown app:app /app/results
WORKDIR /app
COPY --from=build --chown=app:app /app/.venv /app/.venv
USER app
ENTRYPOINT ["python", "-m", "sample_package.steps"]
CMD ["run"]
