# devops

How treporting runs: what is started to see reporter-trace and viewer-trace working from the code
of [trace](https://github.com/treporting/trace), which port each listens on, and which data each
reads. It is written for whoever starts the product on a machine of their own.

## Environment

reporter-trace and viewer-trace run as two images, started together as a stack by
`reporter/docker-compose.yml` of trace:

| Service | Container | Port | What it is |
|---|---|---|---|
| reporter-trace | `reporter-trace-mem-small` | 8086 | the REST API under `/api/v1`, no pages |
| viewer-trace | `viewer-trace-mem-small` | **8087** | nginx with the pages of the viewer; it proxies `/api` to `reporter-trace:8080` over the network of the stack, so this port serves both |

The viewer is the one to open in a browser: `http://localhost:8087/index.html`, the page of the demo,
which leads on to app-trace.html.

reporter-trace answers from exactly one source of data, chosen when it is started, for the life of
the process. The compose file generates the data; an overlay puts the same two images on another
source. Each stack is named after its source, and its containers are `reporter-<stack>` and
`viewer-<stack>`:

| Source | Option | Started with | Stack | `/api/v1/version` says |
|---|---|---|---|---|
| data generated at startup, as many as `TRACE_FORMAT` names: `tiny`, `small`, `medium`, `large`, `big` | `-synthetic` | `docker-compose.yml`, `small` by default | `trace-mem-small` | `mem=small` |
| the json file such data were written to | `-fd` | `docker-compose.file.yml`, `DATA_FILE` | `trace-mem-file` | `file=/data/data.json` |
| a sqlite file, read per request | `-sqlite` | `docker-compose.sqlite.yml`, `SQLITE_FILE` | `trace-live-sqlite` | `sqlite:/data/store.db` |
| a branch of a gel instance, read per request | `-fo`, `-branch` | `docker-compose.live.yml`, `GEL_OPTIONS` and `GEL_BRANCH` in `.env` | `trace-live-gel` | `gel:testdata` |

A name of a container holds for the whole of docker, so two stacks running at once need names of
their own; the services keep theirs, since each stack has a network of its own.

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

`TRACE_FORMAT=medium` in front of it starts with more data, as the stack `trace-mem-medium`;
`TRACE_API_PORT` and `TRACE_VIEWER_PORT` move the two ports.

Another source runs as a second stack beside the first, under its own name and ports of its own,
e.g. a sqlite file, with the same three variables:

    REVISION=$(sh cmd/reporter-trace/revision.sh) \
    BUILT=$(date -u +%Y-%m-%dT%H:%MZ) \
    VIEWER_BUILD=$(git rev-list --count HEAD) \
    SQLITE_FILE=/path/to/medium.db TRACE_API_PORT=8286 TRACE_VIEWER_PORT=8287 \
    docker compose -f docker-compose.yml -f docker-compose.sqlite.yml up -d --build

The overlay names the stack and its containers itself, `trace-live-sqlite` here. The ports go on
the command line, because a list in an overlay is added to and not replaced.

## An import with extractor-trace

The demo shows generated data. What the repositories of the product hold gets into a sqlite file
by extractor-trace, with the package extractyaml, and the stack `trace-live-sqlite` shows that
file. Both programs are built from the root of a checkout of trace:

    go build -o <dir>/extractor-trace ./extractor/cmd/extractor-trace
    go build -o <dir>/extractyaml ./extractor/cmd/extractyaml

The configuration of the import is `extractor/cmd/extractor-trace/configurations/product.yaml` of
trace. It names the repositories, the subsystems and the libraries each release delivers, but no
storage. One line more names the sqlite file, which the first run creates:

    { cat extractor/cmd/extractor-trace/configurations/product.yaml
      echo "storage: sqlite:<dir>/product.db"; } > <dir>/product.yaml

The access to GitHub comes from the environment, never from the configuration:

    export GITHUB_TOKEN=$(gh auth token)

One run per repository, and in trace and connector one per subsystem and library.
specs-and-deploy-product comes first, because it writes the releases the libraries of trace and
connector are delivered into. The head of `product.yaml` lists the runs; from `<dir>`:

    ./extractor-trace -config product.yaml -repo specs-and-deploy-product -t '*' \
        -plugin "$PWD/extractyaml"
    ./extractor-trace -config product.yaml -repo trace -lproject trace/reporter -t P050.0 \
        -plugin "$PWD/extractyaml"
    # and so on for each subsystem and library the head of product.yaml names

A run goes on past a library that fails, and ends with exit 1 after the last one where any did.
Measured on 2026-12-16, up to P051: the run of specs-and-deploy-product took 3 minutes and 551
requests, the 16 runs of trace 4.5 minutes and 434, the 8 runs of connector 40 seconds and about
60. That is about 1050 of the 5000 requests GitHub allows per hour. `gh api rate_limit` answers
from another pool and is no measure of it. The headers of a real request tell what is left and
when it is reset:

    curl -s -D - -o /dev/null -H "Authorization: Bearer $GITHUB_TOKEN" \
        https://api.github.com/repos/treporting/trace | grep -i '^x-ratelimit-\(remaining\|reset\)'

The file then goes to the stack `trace-live-sqlite`, from `reporter/` of trace, as in the demo
with the overlay and the three variables:

    REVISION=$(sh cmd/reporter-trace/revision.sh) \
    BUILT=$(date -u +%Y-%m-%dT%H:%MZ) \
    VIEWER_BUILD=$(git rev-list --count HEAD) \
    SQLITE_FILE=<dir>/product.db TRACE_API_PORT=8286 TRACE_VIEWER_PORT=8287 \
    docker compose -f docker-compose.yml -f docker-compose.sqlite.yml up -d --build

`http://localhost:8287/index.html` shows it; `/api/v1/version` says `sqlite:/data/store.db`.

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
| 2.1.1 | 2026-12-15 | the viewer is opened at index.html | #204 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 3.1.1 | 2026-12-15 | An import with extractor-trace | #206 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 4.1.1 | 2026-12-16 | the build stamps in the commands of trace-live-sqlite | #215 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 5.1.1 | 2026-12-16 | An import with extractor-trace: the requests and times as measured, the runs of connector | #217 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
