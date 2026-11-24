FROM mcr.microsoft.com/devcontainers/java:1-21-bookworm

ARG NODE_MAJOR=26
ARG NODE_VERSION=26.13.1
ARG NPM_VERSION=11.20.0
ARG PNPM_VERSION=12.23.0

# The base image may include the Yarn APT repository. If its signing key is
# missing or stale, `apt-get update` fails with NO_PUBKEY and blocks all package
# installation. This project uses pnpm, so remove only that optional repository;
# keep APT signature verification enabled for every remaining repository.
# Then install the PostgreSQL client, Node.js, and the pinned pnpm version.
RUN set -eu; \
    for source in /etc/apt/sources.list.d/*; do \
        [ -f "$source" ] || continue; \
        if grep -qF "dl.yarnpkg.com" "$source"; then rm -f "$source"; fi; \
    done; \
    if [ -f /etc/apt/sources.list ]; then sed -i '/dl\.yarnpkg\.com/d' /etc/apt/sources.list; fi; \
    apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl postgresql-client \
    && curl -fsSL "https://deb.nodesource.com/setup_${NODE_MAJOR}.x" | bash - \
    && apt-get install -y --no-install-recommends "nodejs=${NODE_VERSION}-1nodesource1" \
    && npm install --global --allow-scripts=pnpm "npm@${NPM_VERSION}" "pnpm@${PNPM_VERSION}" \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace
