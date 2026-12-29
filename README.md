Steps for generating olsrd2 Debian packages via Docker container.

Source: OONF (https://github.com/OLSR/OONF) [1] 

# Commands

All .deb files are finally stored in $DIR of the docker host.

## Debian 11

[1] commit 8397c64ee044ed87cb116b8cc213615aa085c177  # v0.15.1-96 (96 commits after tag 0.15.1)

    docker build --network=host -f Dockerfile.debian11 -t build-oonf-debian11 .
    DIR=/tmp/oonf-build-share/
    mkdir $DIR
    docker run --network=host --detach=false --rm -v $DIR:/oonf/mount build-oonf-debian11

## Debian 12

[1] commit 78730b71eaa216972788b9dd2f75eb5c5cc0aaa8  # v0.15.1-118 (118 commits after tag 0.15.1)

    docker build --network=host -f Dockerfile.debian12 -t build-oonf-debian12 .
    DIR=/tmp/oonf-build-share/
    mkdir $DIR
    docker run --network=host --detach=false --rm -v $DIR:/oonf/mount build-oonf-debian12

## Debian 13

[1] commit 186287e932b7ec8c94d2cbfb354af2aa9b2cbe95  # v0.15.1-189 (189 commits after tag 0.15.1)

    docker build --network=host -f Dockerfile.debian12 -t build-oonf-debian13 .
    DIR=/tmp/oonf-build-share/
    mkdir $DIR
    docker run --network=host --detach=false --rm -v $DIR:/oonf/mount build-oonf-debian13
