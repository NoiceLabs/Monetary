# syntax=docker/dockerfile:1
# Stage 1: Build wheel dependencies (bcrypt needs a compiler at build time only)
FROM python:3.11-slim AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_ROOT_USER_ACTION=ignore

WORKDIR /build

# bcrypt (and other wheels with C extensions) need a compiler at build time only.
# These tools are discarded in the final runtime stage.
RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential \
        libffi-dev \
        python3-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
# Install into an isolated prefix so we can copy only runtime files later.
RUN pip install --prefix=/install --no-warn-script-location -r requirements.txt

# Stage 2: Runtime — minimal, non-root, no build tools, no compiler.
FROM python:3.11-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    MONETARY_ENV=production \
    MONETARY_DATA_DIR=/data \
    MONETARY_ENABLE_DOCS=false

WORKDIR /app

# Dedicated unprivileged user and the persistent data directory.
RUN groupadd -r monetary && useradd -r -g monetary -d /home/monetary -s /usr/sbin/nologin monetary \
    && mkdir -p /data /home/monetary \
    && chown -R monetary:monetary /data /app /home/monetary

# Copy only the installed packages (no compiler, no pip cache, no build deps).
COPY --from=builder /install /usr/local

# Copy the application package (ownership to the non-root user).
COPY --chown=monetary:monetary monetary ./monetary

# SQLite lives here; mount a volume at runtime so data survives container restarts.
VOLUME ["/data"]

USER monetary

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')" || exit 1

# --proxy-headers lets uvicorn trust X-Forwarded-Proto/Host from a reverse proxy.
CMD ["uvicorn", "monetary.presentation.api.app:app", "--host", "0.0.0.0", "--port", "8000", "--proxy-headers"]
