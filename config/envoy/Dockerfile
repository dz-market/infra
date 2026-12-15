ARG ENVOY_IMAGE=envoyproxy/envoy:v1.39.3

FROM ${ENVOY_IMAGE} AS envoy

USER root

RUN apt-get update \
    && apt-get install -y --no-install-recommends gettext-base \
    && rm -rf /var/lib/apt/lists/*

COPY --chmod=755 config/envoy/scripts/entrypoint.sh /usr/local/bin/edge-entrypoint

COPY config/envoy/envoy.yml \
    config/envoy/listeners.yml \
    config/envoy/routes.yml \
    config/envoy/clusters.yml \
    /etc/envoy/

ENTRYPOINT ["/usr/local/bin/edge-entrypoint"]

CMD ["envoy", "-c", "/etc/envoy/envoy.yml"]