# devops

How treporting runs: what is started to see reporter-trace and viewer-trace working from the code
of [trace](https://github.com/treporting/trace), which port each listens on, and which data each
reads. It is written for whoever starts the product on a machine of their own.

## Environment

reporter-trace and viewer-trace run as two images, started together by
`reporter/docker-compose.yml` of trace:

| Service | Container | Port | What it is |
|---|---|---|---|
| reporter-trace | `trace-reporter-trace-1` | 8086 | the REST API under `/api/v1`, no pages |
| viewer-trace | `trace-viewer-trace-1` | **8087** | nginx with the pages of the viewer; it proxies `/api` to `reporter-trace:8080` over the network of the stack, so this port serves both |

The viewer is the one to open in a browser: `http://localhost:8087/app-trace.html`.

reporter-trace answers from exactly one source of data, chosen when it is started, for the life of
the process. The compose file generates the data; an overlay puts the same two images on another
source:

| Source | Option | Started with | `/api/v1/version` says |
|---|---|---|---|
| data generated at startup, as many as `TRACE_FORMAT` names: `tiny`, `small`, `medium`, `large`, `big` | `-synthetic` | `docker-compose.yml`, `medium` by default | `mem=medium` |
| the json file such data were written to | `-fd` | `docker-compose.file.yml`, `DATA_FILE` | `file=/data/data.json` |
| a sqlite file, read per request | `-sqlite` | `docker-compose.sqlite.yml`, `SQLITE_FILE` | `sqlite:/data/store.db` |
| a branch of a gel instance, read per request | `-fo`, `-branch` | `docker-compose.live.yml`, `GEL_OPTIONS` and `GEL_BRANCH` in `.env` | `gel:testdata` |

`small` builds in seconds and holds every kind of object; `medium` holds about two million objects
and takes about 3 GiB of memory in its container.

## The demo on this machine

From `reporter/` of a checkout of trace. The three variables say what is built: the revision of
reporter-trace and the time it was built, which `/api/v1/version` answers, and the number of commits
the viewer was built from, which its foot shows. Without them both answer `unknown`:

    REVISION=$(sh cmd/reporter-trace/revision.sh) \
    BUILT=$(date -u +%Y-%m-%dT%H:%MZ) \
    VIEWER_BUILD=$(git rev-list --count HEAD) \
    docker compose -f docker-compose.yml up -d --build

`TRACE_FORMAT=small` in front of it starts with less data; `TRACE_API_PORT` and
`TRACE_VIEWER_PORT` move the two ports.

Another source runs as a second stack beside the first, under a project name and ports of its own,
e.g. a sqlite file:

    SQLITE_FILE=/path/to/medium.db TRACE_API_PORT=8286 TRACE_VIEWER_PORT=8287 \
    docker compose -p trace-sqlite -f docker-compose.yml -f docker-compose.sqlite.yml up -d --build

`-p` is needed: without it compose replaces the containers of the first stack. The ports go on the
command line, because a list in an overlay is added to and not replaced.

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
