# MongoDB für die Plattform: das offizielle Image, aktualisiert und ohne gosu (läuft nie als root).
FROM docker.io/library/mongo:8.0.40-noble@sha256:c64925bc6136f6046740ea268a9d0e6a989121bbc4bb788c944520005c368fb6
USER root
RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/* /usr/local/bin/gosu
USER 999
