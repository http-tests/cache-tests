# Ubuntu packages an older Traffic Server release line, so take the latest
# stable release from the Traffic Server image.
FROM --platform=linux/amd64 trafficserver/trafficserver:10.2.1 AS trafficserver


FROM --platform=linux/amd64 ubuntu:rolling
LABEL maintainer="Mark Nottingham <mnot@mnot.net>"


# package installs

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    nodejs npm git openssh-client telnet \
    squid \
    nginx \
    libssl3t64 libpcre2-8-0 zlib1g libhwloc15 libcap2 liblzma5 libjemalloc2 libzstd1 libudev1 \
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

COPY --from=trafficserver /opt/ /opt/
COPY trafficserver/ip_allow.yaml /opt/etc/trafficserver/ip_allow.yaml
COPY trafficserver/records.yaml /opt/etc/trafficserver/records.yaml
COPY trafficserver/remap.config /opt/etc/trafficserver/remap.config
COPY trafficserver/plugin.config /opt/etc/trafficserver/plugin.config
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
