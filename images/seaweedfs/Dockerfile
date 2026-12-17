# SeaweedFS (Dateiablage des Hinata-Servers): offizielles Image, aktualisiert, läuft ohne root.
# entrypoint.sh stammt aus hinata-server (deploy/seaweedfs) und schreibt die Zugänge nach /etc/seaweedfs.
# weed wird aus dem Quelltext des Release-Tags gebaut: das ausgelieferte Binary ist mit einem Go und einem
# golang.org/x/net mit hohen Lücken gebaut. Neues Go, x/net auf den behobenen Stand, sonst unverändert.
FROM docker.io/library/golang:1.27.5-alpine@sha256:5f45016684b61f62471a0fb44e9f5db16a4583df2cd2897c8e601123415c124d AS weed
RUN apk add --no-cache git && git clone -q https://github.com/seaweedfs/seaweedfs /src && cd /src \
 && git checkout -q de24ffb097c85e6db7facb198439db38c8952b3a \
 && go get golang.org/x/net@v0.64.0 \
 && cd weed && CGO_ENABLED=0 go build -trimpath \
      -ldflags "-extldflags -static -X github.com/seaweedfs/seaweedfs/weed/util/version.COMMIT=de24ffb" -o /out/weed .

FROM docker.io/chrislusf/seaweedfs:4.58@sha256:f26673b1a6c7545d8b68f70513ebe07b71d2c5d1173357039e5b679bcb5ea168
USER root
RUN apk upgrade --no-cache
COPY --from=weed /out/weed /usr/bin/weed
COPY entrypoint.sh /opt/hinata/entrypoint.sh
USER 1000
ENTRYPOINT ["/bin/sh", "/opt/hinata/entrypoint.sh"]
