# ---- build stage: the original GOPATH-era Go build, unchanged ----
# (kept on golang:1.7 so the gvt/vendor restore + build behave exactly as before)
FROM golang:1.7 AS build
RUN mkdir /app
COPY . /go/src/github.com/microservices-demo/catalogue/
COPY images/ /images/
RUN go get -u github.com/FiloSottile/gvt
RUN cd /go/src/github.com/microservices-demo/catalogue && gvt restore
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o /app/main github.com/microservices-demo/catalogue/cmd/cataloguesvc

# ---- runtime stage: tiny image, just the static binary + seed images ----
# The binary is CGO_ENABLED=0 (fully static), so it runs on a minimal Alpine base.
# Drops the image from ~1.2 GB (the whole Go toolchain) to ~20 MB.
FROM alpine:3.20
RUN apk add --no-cache ca-certificates \
  && adduser -D -u 1000 app
COPY --from=build /app/main /app/main
COPY --from=build /images /images
RUN chown -R app /app/main /images
USER app
EXPOSE 8081
CMD ["/app/main", "-port=8081", "-images=/images/"]
