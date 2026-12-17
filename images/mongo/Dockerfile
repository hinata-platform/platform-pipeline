# MongoDB für die Plattform: das offizielle Image, aktualisiert, ohne alles, was nie als root-loser Dienst gebraucht wird.
# mongodump/mongorestore werden aus dem Quelltext gebaut (die ausgelieferten enthalten eine Bibliothek mit hoher Lücke),
# golang.org/x/net auf den behobenen Stand gehoben (der Quelltext verlangt noch 0.62.0).
FROM docker.io/library/golang:1.27.5-bookworm@sha256:d4287285014a0f2664e06158c254c19ac707abbdc2120e66cf6a5b6b6d29ed8f AS tools
RUN git clone -q https://github.com/mongodb/mongo-tools /src && cd /src && git checkout -q 96bb934931a576e49397338ecef75705c379b52c \
 && go get golang.org/x/net@v0.64.0 && go mod vendor \
 && CGO_ENABLED=0 go build -mod=vendor -trimpath -o /out/mongodump ./mongodump/main \
 && CGO_ENABLED=0 go build -mod=vendor -trimpath -o /out/mongorestore ./mongorestore/main

FROM docker.io/library/mongo:8.0.40-noble@sha256:c64925bc6136f6046740ea268a9d0e6a989121bbc4bb788c944520005c368fb6
USER root
# login und passwd (shadow-utils, Lücke ohne Fix) braucht ein Dienst ohne root und ohne Anmeldung nie.
RUN apt-get update && apt-get upgrade -y \
 && dpkg --purge --force-remove-essential --force-depends login passwd \
 && rm -rf /var/lib/apt/lists/* /usr/local/bin/gosu /opt/js-yaml \
      /usr/local/bin/docker-entrypoint.sh /docker-entrypoint-initdb.d \
      /usr/bin/bsondump /usr/bin/mongoexport /usr/bin/mongofiles /usr/bin/mongoimport /usr/bin/mongostat /usr/bin/mongotop
COPY --from=tools /out/mongodump /out/mongorestore /usr/bin/
USER 999
ENTRYPOINT []
CMD ["mongod"]
