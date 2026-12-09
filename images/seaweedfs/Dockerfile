# SeaweedFS (Dateiablage des Hinata-Servers): offizielles Image, aktualisiert, läuft ohne root.
# entrypoint.sh stammt aus hinata-server (deploy/seaweedfs) und schreibt die Zugänge nach /etc/seaweedfs.
FROM docker.io/chrislusf/seaweedfs:4.48@sha256:4e61d15fd35994cb1e43e1e553dff106794841fd9a99ade2fc8c8bfce4d7872d
USER root
RUN apk upgrade --no-cache
COPY entrypoint.sh /opt/hinata/entrypoint.sh
USER 1000
ENTRYPOINT ["/bin/sh", "/opt/hinata/entrypoint.sh"]
