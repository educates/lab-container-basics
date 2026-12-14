---
title: System Packages
---

The base images for the Linux distributions are minimal and will be missing various packages you may be used to having available.

Although you strictly only need to install additional system packages that your application needs to run, it is a good idea to include packages for tools you may need when debugging the operation of your application when running in a container.

Change location to the `~/exercises/greeting-v3` sub directory.

```execute
cd ~/exercises/greeting-v3
```

View the contents of the `Dockerfile` by running:

```execute
cat Dockerfile
```

This time you should see:

```
FROM alpine:3.25

RUN apk add --no-cache findutils procps-ng which

COPY hello goodbye /

CMD [ "/hello" ]
```

The `RUN` instruction allows you to run a command in the context of the container being used to create your image. In this case we are using the `apk` package manager for Alpine to install the `findutils`, `procps-ng` and `which` packages. The Alpine base image gets commands such as `find`, `ps` and `which` from `busybox`, which provides cut-down versions of them. These packages replace them with the full versions, which have the options you may be used to from other Linux distributions.

Although having basic UNIX utilities available is useful, you don't need to have documentation files for them. If the package manager for the Linux distribution you are using supports it, exclude installation of documentation files. Alpine does this for you, as it puts documentation in separate `-doc` packages, which `apk add` doesn't install unless you ask for them. With Fedora you would get the same result by adding the `--setopt=tsflags=nodocs` option to `dnf install`.

Build the image by running:

```execute
docker build -t greeting .
```

List the layers of the container image created:

```execute
docker history greeting
```

You will see that the `RUN` instruction is reflected in the container image as its own separate layer.

You can include as many `RUN` instructions as you want in a `Dockerfile`, but be mindful that each will result in a separate layer, and removing temporary files in a new `RUN` instruction which were created in a prior layer doesn't actually reclaim the space they used.

This is why the example above passes the `--no-cache` option to `apk add`. Without it, `apk` keeps about 3MB of package index files in `/var/cache/apk`, which aren't required at runtime. With it, `apk` uses no local cache, so nothing is left behind when the layer is committed.

Package managers without such an option need a cleanup command, and it has to run as part of the same `RUN` instruction, joined to the install command using `&&`. With a Debian base image, for example, you would use:

```
RUN apt-get update && \
    apt-get install -y --no-install-recommends procps && \
    rm -rf /var/lib/apt/lists/*
```

This ensures that the package lists downloaded by `apt-get update` are removed before the layer is committed, thus avoiding any unnecessary bloat in the size of the container image.

When we added this `RUN` command, you may also have noted that we did not add it at the end of the `Dockerfile`, and instead inserted it at the start.

This order was chosen to take advantage of how caching works when performing builds. To illustrate how caching works, change the contents of the `hello` script by running:

```execute
sed -i 's/"Hello"/"Hello from Alpine"/' hello
```

and run the build again.

```execute
docker build -t greeting --progress plain .
```

You should see output similar to:

```
#0 building with "default" instance using docker driver

#1 [internal] load build definition from Dockerfile
#1 transferring dockerfile: 144B done
#1 DONE 0.0s

#2 [internal] load metadata for docker.io/library/alpine:3.25
#2 DONE 0.1s

#3 [internal] load .dockerignore
#3 transferring context: 2B done
#3 DONE 0.0s

#4 [internal] load build context
#4 transferring context: 98B done
#4 DONE 0.0s

#5 [1/3] FROM docker.io/library/alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
#5 resolve docker.io/library/alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc done
#5 DONE 0.0s

#6 [2/3] RUN apk add --no-cache findutils procps-ng which
#6 CACHED

#7 [3/3] COPY hello goodbye /
#7 DONE 0.0s

#8 exporting to image
#8 exporting layers done
#8 exporting manifest sha256:c02e14d3537df03f98ae69cceda932b6f27b5bdfd808c51d6e0230b470bddc94 done
#8 exporting config sha256:170fc985d6ac01dc8d823032fc1d79eb3326bfac3850bf7a757f23f1fce10c76 done
#8 exporting attestation manifest sha256:f0914b354ce9b373ec409876d7041b5d66f6dcc63ae3d31ed5dd44dcb684162a done
#8 exporting manifest list sha256:3950fe226958ff6936fb7ed2cc551b8d71fe9e334899659783e86aed431e00e9 done
#8 naming to docker.io/library/greeting:latest done
#8 unpacking to docker.io/library/greeting:latest done
#8 DONE 0.0s
```

Pay close attention and you will see that the command defined by the `RUN` instruction wasn't executed this time, and instead a cached copy of that layer was used. This is because nothing about the instruction had changed, nor had any base layers changed.

In contrast the `COPY` instruction and subsequent instructions were processed again. This is because we changed the contents of the `hello` script file. The build compares the contents of the files being copied with those used for the cached layer, so it knows it needs to include a fresh copy in the container image. Only changing the modification time of a file, as the `touch` command does, isn't enough to trigger this. Subsequent instructions also had to be re-processed because the previous layers they built on, had changed.

Because of how caching works for layers when doing subsequent builds, it is common practice to include instructions which rarely change earlier in the `Dockerfile`. Installing system packages is one of the best examples of this.

In contrast, instructions related to a custom application would be included later in the `Dockerfile`. That way when making changes to your application, you only need to rebuild the layers corresponding to it, and you don't need to re-install system packages every time. This will speed up your builds.
