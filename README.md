Steps for generating olsrd2 Debian packages via Docker container.

Source: OONF (https://github.com/OLSR/OONF) [1] 

# Commands

All .deb files are finally stored in $DIR of the docker host.

## Debian 11

[1] commit 8397c64ee044ed87cb116b8cc213615aa085c177  # v0.15.1-96 (96 commits after tag 0.15.1)

    sudo docker build -t build-oonf .
    DIR=/tmp/oonf-build-share/
    mkdir $DIR
    sudo docker run --detach=false --rm -v $DIR:/oonf/mount build-oonf
