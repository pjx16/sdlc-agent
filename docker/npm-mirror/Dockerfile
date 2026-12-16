FROM verdaccio/verdaccio:7.2.0@sha256:246ec50392b5c89f78fd1b8670d047d264ee1ea392963b1b970309e57ece8b5a
LABEL org.opencontainers.image.source="https://github.com/pjx16/sdlc-agent" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.description="SDLC agent read-only npm mirror (Verdaccio)"
USER root
# Alpine security updates on top of the pinned base, and no npm/npx/corepack: Verdaccio serves packages, it never runs npm.
RUN apk upgrade --no-cache \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack
COPY config.yaml /verdaccio/conf/config.yaml
USER 10001
