# syntax=docker/dockerfile:1
FROM ubuntu:26.04@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd AS builder

ARG MEMCACHED_VERSION=1.6.47

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential ca-certificates curl libevent-dev pkg-config \
    && curl -fsSL "https://memcached.org/files/memcached-${MEMCACHED_VERSION}.tar.gz" \
        | tar xz -C /tmp \
    && cd "/tmp/memcached-${MEMCACHED_VERSION}" \
    && ./configure --prefix=/opt/memcached \
    && make -j"$(nproc)" \
    && make install \
    && strip /opt/memcached/bin/memcached \
    && rm -rf /var/lib/apt/lists/*

FROM ubuntu:26.04@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd

ARG MEMCACHED_VERSION=1.6.47

LABEL org.opencontainers.image.title="memcached" \
      org.opencontainers.image.description="memcached packaged with love by KubeLauncher" \
      org.opencontainers.image.vendor="KubeLauncher" \
      org.opencontainers.image.version="${MEMCACHED_VERSION}" \
      org.opencontainers.image.source="https://github.com/kubelauncher/docker" \
      org.opencontainers.image.documentation="https://github.com/kubelauncher/docker/blob/main/images/memcached/README.md"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
        libevent-2.1-7t64 ca-certificates tzdata netcat-openbsd \
    && groupadd -r -g 1001 memcached \
    && useradd -r -u 1001 -g memcached -G 0 -d /data memcached \
    && mkdir -p /data \
    # Support arbitrary user ids (OpenShift): the dir is owned by the root group
    # (GID 0) and group perms mirror the owner, so any UID in group 0 can
    # read/write it.
    && chown -R 1001:0 /data \
    && chmod -R g=u /data \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/memcached/bin/memcached /usr/local/bin/memcached
COPY rootfs/entrypoint.sh /opt/memcached/entrypoint.sh
RUN chmod +x /opt/memcached/entrypoint.sh

ENV MEMCACHED_PORT="11211" \
    MEMCACHED_MEMORY="64" \
    MEMCACHED_MAX_CONNECTIONS="1024" \
    MEMCACHED_EXTRA_FLAGS=""

EXPOSE 11211

USER 1001
ENTRYPOINT ["/opt/memcached/entrypoint.sh"]
CMD ["memcached"]
