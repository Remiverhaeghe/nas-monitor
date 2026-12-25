FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

RUN apk add --no-cache curl jq restic \
    && mkdir /source /repository \
    && chown nobody:nobody /source /repository

COPY --chmod=755 run-every backup flaky-sync /usr/local/bin/

USER nobody
WORKDIR /tmp
