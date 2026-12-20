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

# busybox 1.38.0-r13 aus Alpines eigenem Bauplan (aports, 3.25-stable), samt dessen Testlauf: Alpine liefert diese
# Fassung bisher nur für x86_64, das Paket für ARM64 steht noch auf r9.
# Die Stufe kann weg, sobald Alpine 3.25 für aarch64 busybox ab 1.38.0-r13 ausliefert.
FROM docker.io/library/alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e AS busybox
RUN apk upgrade --no-cache && apk add --no-cache alpine-sdk && adduser -D -G abuild build
USER build
WORKDIR /home/build
RUN abuild-keygen -a -n -q
USER root
RUN cp .config/abuild/*.rsa.pub /etc/apk/keys/
USER build
RUN git init -q aports && cd aports \
 && git remote add origin https://github.com/alpinelinux/aports.git \
 && git sparse-checkout set main/busybox \
 && git fetch -q --depth 1 --filter=blob:none origin 4d62dac8d4f41291a4424ce7bc29773a53d72336 \
 && git checkout -q FETCH_HEAD \
 && cd main/busybox && REPODEST=/home/build/packages abuild -r

FROM docker.io/chrislusf/seaweedfs:4.58@sha256:f26673b1a6c7545d8b68f70513ebe07b71d2c5d1173357039e5b679bcb5ea168
USER root
# Höchste Version gewinnt: liefert Alpine eine neuere Fassung als die selbst gebaute, nimmt apk die von Alpine
RUN --mount=type=bind,from=busybox,source=/home/build,target=/mnt/busybox \
    cp /mnt/busybox/.config/abuild/*.rsa.pub /etc/apk/keys/ \
 && apk upgrade --no-cache --repository /mnt/busybox/packages/main \
 && (cd /mnt/busybox/.config/abuild && for k in *.rsa.pub; do rm "/etc/apk/keys/$k"; done)
COPY --from=weed /out/weed /usr/bin/weed
COPY entrypoint.sh /opt/hinata/entrypoint.sh
USER 1000
ENTRYPOINT ["/bin/sh", "/opt/hinata/entrypoint.sh"]
