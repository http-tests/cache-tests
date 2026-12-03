# trafficserver build

# Ubuntu packages an older Traffic Server release line, so build the latest
# stable release from source.
FROM --platform=linux/amd64 ubuntu:rolling AS trafficserver-build

ARG TS_VERSION=10.2.1
ARG TS_SHA512=dbb532fa5714540524853ddeb709871de3f7ab5b363b13fbb16ccb23863fd379e691f3689bb7279aaff6dd5250bf5bfe9a37fc7c748276d57485104414919822

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    build-essential cmake ninja-build pkg-config ca-certificates curl bzip2 python3 \
    libssl-dev libpcre2-dev zlib1g-dev libhwloc-dev libcap-dev libbrotli-dev liblzma-dev libncurses-dev \
    && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL -o /tmp/ts.tar.bz2 https://downloads.apache.org/trafficserver/trafficserver-${TS_VERSION}.tar.bz2 \
    && echo "${TS_SHA512}  /tmp/ts.tar.bz2" | sha512sum -c - \
    && mkdir /tmp/ts && tar xjf /tmp/ts.tar.bz2 -C /tmp/ts --strip-components=1 \
    && cmake -S /tmp/ts -B /tmp/ts/build -G Ninja \
       -DCMAKE_BUILD_TYPE=Release \
       -DBUILD_TESTING=OFF \
       -DCMAKE_INSTALL_PREFIX=/usr/local \
       -DCMAKE_INSTALL_SYSCONFDIR=/etc/trafficserver \
       -DCMAKE_INSTALL_RUNSTATEDIR=/var/run/trafficserver \
       -DCMAKE_INSTALL_LOGDIR=/var/log/trafficserver \
       -DCMAKE_INSTALL_CACHEDIR=/var/cache/trafficserver \
    && cmake --build /tmp/ts/build \
    && DESTDIR=/out cmake --install /tmp/ts/build


FROM --platform=linux/amd64 ubuntu:rolling
LABEL maintainer="Mark Nottingham <mnot@mnot.net>"


# package installs

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    nodejs npm git openssh-client telnet \
    squid \
    nginx \
    libssl3t64 libpcre2-8-0 zlib1g libhwloc15 libcap2 libbrotli1 liblzma5 libncursesw6 \
    apache2 \
    varnish \
    golang \
    haproxy \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get clean


# squid

COPY squid/squid.conf /etc/squid/conf.d/cache-test.conf

ENV SQUID_CACHE_DIR=/var/spool/squid
ENV SQUID_LOG_DIR=/var/log/squid
ENV SQUID_USER=proxy
EXPOSE 8001


# nginx

RUN mkdir /var/cache/nginx
COPY nginx/nginx.conf /etc/nginx/sites-enabled/cache-test.conf
EXPOSE 8002


# trafficserver

COPY --from=trafficserver-build /out/usr/local/ /usr/local/
COPY --from=trafficserver-build /out/etc/trafficserver/ /etc/trafficserver/
RUN ldconfig && useradd --system --no-create-home --shell /usr/sbin/nologin trafficserver

COPY trafficserver/ip_allow.yaml /etc/trafficserver/ip_allow.yaml
COPY trafficserver/records.yaml /etc/trafficserver/records.yaml
COPY trafficserver/remap.config /etc/trafficserver/remap.config
COPY trafficserver/storage.config /etc/trafficserver/storage.config

ENV TS_RUN_DIR=/var/run/trafficserver
ENV TS_CACHE_DIR=/var/cache/trafficserver
ENV TS_LOG_DIR=/var/log/trafficserver
ENV TS_USER=trafficserver
EXPOSE 8003


# apache

RUN a2enmod cache_socache
RUN a2enmod cache_disk
RUN a2enmod proxy_http

COPY apache/ports.conf /etc/apache2/ports.conf
COPY apache/apache.conf /etc/apache2/sites-enabled/cache-test.conf
EXPOSE 8004


# varnish

EXPOSE 8005


# caddy

RUN go install github.com/caddyserver/xcaddy/cmd/xcaddy@latest
RUN ~/go/bin/xcaddy build --with github.com/caddyserver/cache-handler
COPY caddy/Caddyfile /etc/caddy/Caddyfile
EXPOSE 8006


# haproxy

COPY haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg
EXPOSE 8007


# setup

COPY setup.sh /sbin/setup.sh
RUN chmod 755 /sbin/setup.sh
RUN /sbin/setup.sh

# serve

COPY serve.sh /sbin/serve.sh
RUN chmod 755 /sbin/serve.sh


# entrypoint

COPY entrypoint.sh /sbin/entrypoint.sh
RUN chmod 755 /sbin/entrypoint.sh
ENTRYPOINT ["/sbin/entrypoint.sh"]
CMD []
