---
title: Choosing a Base
---

In the examples so far we have used the `busybox` container image. This image is convenient for demonstrations because it is small, but for real world applications it isn't really suitable.

For real world applications you will want to choose a more complete base image built from one of the more popular Linux distributions.

Popular choices for base images are:

* [Fedora](https://hub.docker.com/_/fedora)
* [CentOS](https://hub.docker.com/_/centos)
* [Debian](https://hub.docker.com/_/debian)
* [Ubuntu](https://hub.docker.com/_/ubuntu)
* [Alpine](https://hub.docker.com/_/alpine)

For the remainder of this workshop we will be using an Alpine base image. Alpine builds on the same `busybox` commands, but adds the `musl` C library and the `apk` package manager, and its base image is still only a few megabytes to download.

Delete the `greeting` image created from the `busybox` image.

```execute
docker rmi greeting
```

Change location to the `~/exercises/greeting-v2` sub directory.

```execute
cd ~/exercises/greeting-v2
```

View the contents of the `Dockerfile` by running:

```execute
cat Dockerfile
```

This time you should see:

```
FROM alpine:3.25

COPY hello goodbye /

CMD [ "/hello" ]
```

Only the `FROM` instruction has been changed. This time the `alpine:3.25` base image is referenced instead of the `busybox` image.

Build the image by running:

```execute
docker build -t greeting .
```

The build may take a little bit longer as the `alpine` base image needs to be pulled down, although it is only slightly larger than the more minimal `busybox` base image.

When the build has completed check that the container image runs:

```execute
docker run --rm greeting
```

Run the image again but this time create an interactive shell. The Alpine base image doesn't include `bash`, so run the `/bin/sh` shell which `busybox` provides.

```execute
docker run -it --rm greeting /bin/sh
```

From the interactive shell, you can dig around inside the container image. You will see that it contains a complete, if minimal, Alpine Linux operating system environment, including the `apk` package manager which is used in the next step.

When you are finished, shutdown the container by running:

```execute
exit
```
