# docker-go

## Overview

Run the Go toolchain in a container based on the official Go image.

## Image

The image is published to GitHub Container Registry for `linux/amd64` and `linux/arm64`.

```sh
docker pull ghcr.io/longkey1/go:latest
```

## Usage

```sh
docker run --rm ghcr.io/longkey1/go:latest go version
```

To work with files in the current directory, mount it at `/work` and pass your host user and group IDs so files created by the container are accessible on the host.

```sh
docker run --rm -v "$PWD:/work" -w /work \
  -e LOCAL_UID="$(id -u)" -e LOCAL_GID="$(id -g)" \
  ghcr.io/longkey1/go:latest go test ./...
```

## Tags and updates

- `latest` follows the official `golang:latest` image.
- Numbered tags (currently `1.27` and `1.26`) follow the latest patch in the two newest stable series listed by Docker Official Images.

Scheduled builds run every Sunday at 00:00 JST. When a new stable series appears, it enters the weekly build and the oldest series drops out. Previously published tags remain available.
