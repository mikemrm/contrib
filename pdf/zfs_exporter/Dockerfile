FROM golang:1.27-alpine AS build

# renovate: datasource=go packageName=github.com/pdf/zfs_exporter/v2
ARG UPSTREAM_VERSION=v2.5.2

RUN apk add git && go install github.com/pdf/zfs_exporter/v2@${UPSTREAM_VERSION}

FROM alpine:3.24

RUN apk add zfs

COPY --from=build /go/bin/zfs_exporter /bin/

EXPOSE 9134

ENTRYPOINT [ "/bin/zfs_exporter" ]
