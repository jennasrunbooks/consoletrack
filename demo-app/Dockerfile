# The demo workload (DEMO_MODE=server, the default) and its traffic generator (DEMO_MODE=loadgen):
# one locked uv environment, run as an unprivileged user with nothing written at runtime. Build
# for the Graviton nodes with `docker buildx build --platform linux/arm64 demo-app/`;
# `make demo-app-image` builds it for the local machine. Bases are pinned by version and
# multi-arch index digest, the same as backend/Dockerfile; bump both together.

FROM ghcr.io/astral-sh/uv:0.13.13@sha256:b22461f453ec935bce4a4c3f81f6a0b108868936a28d19ba268187a561bb27af AS uv

FROM python:3.12.16-slim-trixie@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016 AS build
COPY --from=uv /uv /usr/local/bin/uv
# The image's own Python, never a downloaded one; compiled bytecode, so the runtime user needn't
# write any (the root filesystem is read-only in the cluster).
ENV UV_PYTHON_DOWNLOADS=never UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy \
    UV_PROJECT_ENVIRONMENT=/opt/venv
WORKDIR /app
COPY pyproject.toml uv.lock ./
# --locked fails if uv.lock is stale; dev tools (pytest, ruff) stay out.
RUN uv sync --locked --no-dev --no-install-project
COPY demo_app ./demo_app
RUN python -m compileall -q demo_app

FROM python:3.12.16-slim-trixie@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016
RUN useradd --system --uid 10001 --user-group --no-create-home --home-dir /nonexistent demo-app
COPY --from=build /opt/venv /opt/venv
COPY --from=build /app/demo_app /app/demo_app
# No *_created series on /metrics: Prometheus doesn't need them for rate().
ENV PATH=/opt/venv/bin:$PATH PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 \
    PROMETHEUS_DISABLE_CREATED_SERIES=True
WORKDIR /app
USER 10001
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/healthz', timeout=2)"]
CMD ["python", "-m", "demo_app"]
