---
title: Starting a Container
---

To start an application inside of a container using `docker`, you need to have a container image. The container image acts as a packaging mechanism for distributing an application, and includes the application software, operating system files, libraries and other software required by the application to run.

Prebuilt container images for applications, or a base container image upon which you may build your own container image, are distributed using image registries.

The two main hosted image registry services that exist are [Docker Hub](https://hub.docker.com/) and [Quay.io](https://quay.io/). Support for hosting and distributing container images is also available from Git repository hosting services such as [GitHub](http://github.com/) and [GitLab](https://gitlab.com/).

To pull down and run an existing container image from an image registry using `docker` run:

```execute
docker run docker.io/busybox:latest date
```

The final output should be similar to:

```
Unable to find image 'busybox:latest' locally
latest: Pulling from library/busybox
55d2dadd4bbc: Pull complete
622159812b01: Download complete
Digest: sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4
Status: Downloaded newer image for busybox:latest
Mon Dec 14 12:30:38 UTC 2026
```

The command logs details about the steps taken to pull down the image to the local environment. Once that process is complete, a container is started from the container image and the `date` command specified on the command line is run inside of the container. Because the `date` command exits immediately, the container is shutdown straight away.

In this case the container image which was used was called `busybox`. This is a very minimal Unix-like container image. We specified that the `latest` version of the container image be used, and that it should be pulled from the Docker Hub image registry (`docker.io`).

If you run the command a second time:

```execute
docker run docker.io/busybox:latest date
```

you will see that it executes the `date` command immediately and does not log any details about needing to first pull down the container image. This is because the container image has been cached in the local environment and will be used on subsequent runs.

You can see what container images have been pulled down to the local environment by running:

```execute
docker images
```

This should output details similar to:

```
                                             i Info →   U  In Use
IMAGE            ID             DISK USAGE   CONTENT SIZE   EXTRA
busybox:latest   a46257e06c82       6.22MB         1.92MB    U
```

If necessary, `docker run` will pull down the container image the first time it is required. If you wanted to pull down images in advance of them being run, you can use the `docker pull` command:

```execute
docker pull docker.io/busybox:latest
```
