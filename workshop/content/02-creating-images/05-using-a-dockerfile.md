---
title: Using a Dockerfile
---

Creating a container image interactively by running commands in a running container, or from a tarball created from a saved container image have their uses, but the primary way used to create container images is using a `Dockerfile`.

Change location to the `~/exercises/greeting-v1` sub directory.

```execute
cd ~/exercises/greeting-v1
```

List the files in the directory.

```execute
ls -las
```

The `Dockerfile` defines the details of the base image from which a new container image is to be created, along with the instructions to create it. View the contents of the `Dockerfile` by running:

```execute
cat Dockerfile
```

You should see:

```
FROM busybox:latest

COPY hello goodbye /

CMD [ "/hello" ]
```

The `FROM` instruction in the `Dockerfile` gives the name of the base image.

The `COPY` instruction is used to copy files from the local directory into the image.

The `CMD` instruction is used to set the command which should be run if the container image is run without specifying an explicit command.

To build a container image using the instructions in the `Dockerfile` run:

```execute
docker build -t greeting .
```

Look at the layers of the container image by running:

```execute
docker history greeting
```

The output should be similar to:

```
IMAGE          CREATED         CREATED BY                          SIZE      COMMENT
b5a8e5d7aa52   3 seconds ago   CMD ["/hello"]                      0B        buildkit.dockerfile.v0
<missing>      3 seconds ago   COPY hello goodbye / # buildkit     12.3kB    buildkit.dockerfile.v0
<missing>      7 months ago    BusyBox 1.38.0 (glibc), Debian 13   4.3MB
```

You can see that an entry has been added to the history of the container image for the `COPY` and `CMD` instructions from our `Dockerfile`. Only the `COPY` instruction adds a layer with content. The `CMD` instruction only changes the metadata of the container image, so its entry has a size of `0B`.

To run the container image, run:

```execute
docker run --rm greeting
```

Or to run an alternative command, use:

```execute
docker run --rm greeting /goodbye
```

For a full list of the instructions you can use in a `Dockerfile` check out the [Dockerfile reference](https://docs.docker.com/engine/reference/builder/).
