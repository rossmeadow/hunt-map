# Huntsville hunt map: static web app served by nginx
#
# Base: official NGINX "unprivileged" image on the current stable branch.
#  - stable-alpine floats to the newest patched stable release (rebuild with --pull to pick up fixes)
#  - runs nginx as a non-root user (uid 101) and already listens on 8080
FROM nginx/nginx-unprivileged:stable-alpine

LABEL org.opencontainers.image.title="huntsville-hunt-map" \
      org.opencontainers.image.description="Personal public-land deer and waterfowl map with lot lines and hunt scores for north Alabama"

# Pull in any Alpine package fixes released since the base image was built, then drop back to non-root
USER root
RUN apk upgrade --no-cache
USER 101

COPY --chown=101:101 nginx.conf /etc/nginx/conf.d/default.conf
COPY --chown=101:101 site/ /usr/share/nginx/html/

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://127.0.0.1:8080/healthz || exit 1
