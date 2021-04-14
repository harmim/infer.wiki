# Docker

Atomer can be easily built and run in [Docker](https://www.docker.com).

At first, it is needed to install [Docker Engine](https://docs.docker.com/engine). It is available on a variety of Linux platforms, macOS, and Windows 10. Get it and follow the instructions from https://docs.docker.com/engine/install.

# Docker image for building Atomer from source

There is prepared a Docker image for building Atomer from source. Building this image can take a few hours. These `Dockerfiles` are available:
- [`Dockerfile` for version 1.0.0](https://github.com/harmim/infer/blob/atomicity/docker/atomer-v1.0.0/Dockerfile),
- [`Dockerfile` for version 2.0.0](https://github.com/harmim/infer/blob/atomicity-sets/docker/atomer-v2.0.0/Dockerfile).

The images are based on Debian Linux. After running containers builts from these images, Facebook Infer with Atomer will be compiled and installed system-wide. Moreover, `/infer-atomer-vX.X.X.tar.xz` will contain a binary release of this version ready to distribute.

Using the commands below, these images can be build (other versions can be built by changing `vX.X.X`):
```bash
curl -sL https://github.com/harmim/infer/archive/refs/tags/atomer-v2.0.0.tar.gz | tar -xz
./infer-atomer-v2.0.0/docker/atomer-v2.0.0/run.sh # there is also run.bat for Windows
```
