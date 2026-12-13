# godot-game-template CI

Docker file used for the [`godot-game-template`][ggt] continuos integration.

- https://hub.docker.com/repository/docker/davcri/godot-game-template-ci

[ggt]: https://github.com/crystal-bit/godot-game-template

## Tailored for 64bit desktop builds

The dockerfile is a fork of https://github.com/aBARICHELLO/godot-ci but
stripped of Android, JDK, 32bit export templates and other stuff that I don't use in the
`godot-game-template`.

This optimization reduces the image size from 2.4GB -> 967MB, **~60% less**.

<img width="500" src="./.assets/image_size_comparison.png" />

## Maintainance commands

### Build the image locally

```bash
cd godot-game-template-ci
docker build -t davcri/godot-game-template-ci:4.7 .
```

### Test locally

```bash
docker run --rm davcri/godot-game-template-ci:4.7 godot --version
```

### Push to Docker Hub

```bash
docker login
docker push davcri/godot-game-template-ci:4.7
```

### (Optional) Update latest tag

```bash
docker tag davcri/godot-game-template-ci:4.7 davcri/godot-game-template-ci:latest
docker push davcri/godot-game-template-ci:latest
```

### Update Godot version

Edit `Dockerfile` — change the `GODOT_VERSION` arg at line 19:

```dockerfile
ARG GODOT_VERSION="4.8"
```

Then rebuild and push with the new version tag:

```bash
docker build -t davcri/godot-game-template-ci:4.8 .
docker push davcri/godot-game-template-ci:4.8
```

### Delete old tags from Docker Hub

Go to https://hub.docker.com/r/davcri/godot-game-template-ci/tags, click the tag, and delete.
