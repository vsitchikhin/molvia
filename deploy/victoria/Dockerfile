# VictoriaMetrics single with what it scrapes (MOL-145, В-2): an exact tag, and the config baked in,
# so a change to it is a merge and a rollout, never a file copied to the machine by hand.
FROM victoriametrics/victoria-metrics:v1.157.0@sha256:322a7a92fdcc269280e9c38af94c83bc76827a31b792acbc60e44394e7f29c20 AS runtime

# Alpine's packages up to date, in a layer the release builds afresh (MOL-365, `no-cache-filters`).
RUN apk upgrade --no-cache
COPY deploy/victoria/scrape.yml /etc/victoria/scrape.yml
# Not root (MOL-365): nobody, whose number `victoria-volumes` in the compose file gives `vmdata`.
USER 65534:65534
