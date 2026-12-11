FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

RUN apk add --no-cache curl jq restic \
    && mkdir /source /repository \
    && chown nobody:nobody /source /repository

COPY --chmod=755 run-every backup flaky-sync /usr/local/bin/

USER nobody
WORKDIR /tmp
