# devops

How treporting runs: what is started to see reporter-trace and viewer-trace working from the code
of [trace](https://github.com/treporting/trace), which port each listens on, and which data each
reads. It is written for whoever starts the product on a machine of their own.

## Environment

| Service | Port | What it is |
|---|---|---|
| reporter-trace | 8080 | the REST API under `/api/v1`, no pages; viewer-trace reaches it as `reporter-trace:8080` |
| viewer-trace | **8087** | nginx with the pages of the viewer; it proxies `/api` to reporter-trace, so this port serves both |

The viewer is the one to open in a browser: `http://localhost:8087/app-trace.html`.

reporter-trace answers from exactly one source of data, chosen on its command line for the life of
the process:

| Option | Source | `/api/v1/version` says |
|---|---|---|
| `-synthetic tiny`, `small`, `medium`, `large`, `big` | data generated at startup, by the generator of trace; `tiny` where nothing is named | `mem=small` |
| `-fd <file>` | the json file such data were written to; with `-synthetic` it is where they are written | `file=<file>` |
| `-sqlite <file>` | a sqlite file, read per request | `sqlite:<file>` |
| `-fo <file>`, and `-branch <branch>` | a branch of a gel instance, read per request; the file names the instance and its branch and holds its password, `-branch` reads another branch | `gel:<branch>` |

`-host` sets the address it listens on, `localhost:5005` where none is named.

## The demo on this machine

reporter-trace runs as a program on the machine and viewer-trace as an image beside it, from a
checkout of trace. reporter-trace is built with the revision it is made of, which `/api/v1/version`
answers:

    REVISION=$(sh reporter/cmd/reporter-trace/revision.sh)
    BUILT=$(date -u +%Y-%m-%dT%H:%MZ)
    go build -ldflags "-X github.com/treporting/trace/reporter/routers.revision=$REVISION \
      -X github.com/treporting/trace/reporter/routers.built=$BUILT" \
      -o bin/reporter-trace ./reporter/cmd/reporter-trace
    bin/reporter-trace -host 127.0.0.1:8080 -synthetic small

`small` builds in a few seconds and holds every kind of object; `medium` and above take longer to
build and more memory to hold.

viewer-trace is built with the number of commits, which its foot shows, and started on 8087; its
nginx finds `reporter-trace` on the machine through `host-gateway`:

    docker image build --build-arg VIEWER_BUILD=$(git rev-list --count HEAD) -t viewer-trace viewer/
    docker run -d --name viewer-trace --add-host reporter-trace:host-gateway -p 8087:80 viewer-trace

A new build of the viewer replaces the container, since its image is fixed when it is created:

    docker rm -f viewer-trace
    docker run -d --name viewer-trace --add-host reporter-trace:host-gateway -p 8087:80 viewer-trace

A new build of the reporter is the program stopped and started again; the viewer stays.

## Which build is running

The foot of the viewer, bottom left, reads `v<count>.<revision>`: the number of commits the viewer
was built from, and the revision reporter-trace answers. Both can be read without a browser:

    curl -s http://localhost:8087/api/v1/version
    curl -s http://localhost:8087/maturity.js --compressed | grep -oE '.{6}v[0-9]+.{6}'

The first answers the revision, the time of the build, the source of the data and the number of
objects of each kind; the second the number in the bundle, `v551.` for a viewer built at the 551st
commit.

## Change history

| Version | Date | Change | Reason | By |
|---|---|---|---|---|
| 1.1.1 | 2026-12-15 | - | #202 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
