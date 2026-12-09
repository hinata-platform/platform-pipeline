# SeaweedFS (Dateiablage des Hinata-Servers): offizielles Image, aktualisiert, läuft ohne root.
# entrypoint.sh stammt aus hinata-server (deploy/seaweedfs) und schreibt die Zugänge nach /etc/seaweedfs.
FROM docker.io/chrislusf/seaweedfs:4.57@sha256:ac75168c58bd25cb9a01ae7e41647373c53a20894ed5696f3aa2d17f12a29e6f
USER root
RUN apk upgrade --no-cache
COPY entrypoint.sh /opt/hinata/entrypoint.sh
USER 1000
ENTRYPOINT ["/bin/sh", "/opt/hinata/entrypoint.sh"]
