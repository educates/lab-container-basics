---
title: Inspecting Layers
---

To inspect the layers of the container image you just created, run:

```execute
docker history greeting
```

The output should be similar to:

```
IMAGE          CREATED          CREATED BY                          SIZE      COMMENT
b087ee765a5b   20 seconds ago   sh                                  20.5kB
a46257e06c82   7 months ago     BusyBox 1.38.0 (glibc), Debian 13   4.3MB
```

The top layer has captured the changes you made from the interactive shell session of the running container. The layer below it was inherited from the `busybox` container image.

Because you constructed the container image from a running container, there is no way to see what individual commands you ran, or what files you copied into the container.

To see the metadata for the container image, you can also run:

```execute
docker inspect greeting
```

This includes details on the layers, but also information about the command run when the container image is run, and details of any environment variables set by the container image.
