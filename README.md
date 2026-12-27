# A Docker image for [OpenLDAP](https://www.openldap.org/)

Based on Alpine `3.25`. Using [OpenLDAP](https://git.openldap.org/openldap/openldap) version: `2.6.15`

Can be found on [Docker Hub](https://hub.docker.com/r/botsudo/docker-openldap)

## Supported/built CPU architectures (on the Docker image)

- `linux/386`
- `linux/amd64`
- `linux/arm/v6`
- `linux/arm/v7`
- `linux/arm64/v8`
- `linux/ppc64le`

### No yet supported

- `linux/s390x` -> because the Horust package is not built on s390x

## Pull the image

```sh
docker pull botsudo/docker-openldap
```
