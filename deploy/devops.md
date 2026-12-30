# devops

How treporting runs: what is started to see reporter-trace and viewer-trace working from the code
of [trace](https://github.com/treporting/trace), and reporter-connector and viewer-connector from
the code of [connector](https://github.com/treporting/connector), which port each listens on, and
which data each reads. It is written for whoever starts the product on a machine of their own.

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
| a sqlite file, read per request | `-sqlite` | `docker-compose.sqlite.yml`, `SQLITE_FILE` | `trace-live-sqlite`, or `trace-mem-sqlite` with `TRACE_DATA=mem` | `sqlite:/data/store.db` |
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
e.g. the sqlite file writesynthetic wrote the data of `large` into (see "Generated data in a
store"), with the same three variables:

    REVISION=$(sh cmd/reporter-trace/revision.sh) \
    BUILT=$(date -u +%Y-%m-%dT%H:%MZ) \
    VIEWER_BUILD=$(git rev-list --count HEAD) \
    TRACE_DATA=mem SQLITE_FILE=<dir>/large.db TRACE_API_PORT=8186 TRACE_VIEWER_PORT=8187 \
    docker compose -f docker-compose.yml -f docker-compose.sqlite.yml up -d --build

`http://localhost:8187/app-trace.html` shows it. The overlay names the stack and its containers
after the data the file holds: `trace-mem-sqlite` with `TRACE_DATA=mem`, for generated data, and
`trace-live-sqlite` without it, for the import of our own repositories below. The ports go on the
command line, because a list in an overlay is added to and not replaced.

## Generated data in a store

The demo generates its data at every start. writesynthetic writes the same data once into a store,
for a stack to read from there, e.g. `large` for a measurement of performance. It is built from
the root of a checkout of trace and given the size and exactly one store:

    go build -o <dir>/writesynthetic ./storage/cmd/writesynthetic
    <dir>/writesynthetic -format large -sqlite <dir>/large.db
    <dir>/writesynthetic -format large -fo <dir>/gel-large.json -branch large
    <dir>/writesynthetic -format large -rest http://localhost:5005

- `-sqlite` writes the file, which it creates where there is none.
- `-fo` and `-branch` write a branch of gel, created empty and migrated first as in
  "storage=gel" below. The options file names the instance without a password, e.g.
  `{"host":"localhost","port":5657,"user":"admin","branch":"large"}`.
- `-rest` hands the data to the import of a running reporter-trace that answers from a store it can
  write, e.g. from a sqlite file of its own. The file has to exist, and the reporter listens on
  localhost:5005 by default:

        touch <dir>/large.db
        go run ./reporter/cmd/reporter-trace -sqlite <dir>/large.db

writesynthetic refuses a store that holds data already. Into a sqlite file, measured on 2026-12-25
and 2026-12-26 with trace f1ca05e and 92cfbb9, on a machine with 64 GB of memory:

| Size | Rows | Requirements | Tests | Time | Memory at most |
|---|---|---|---|---|---|
| `tiny` | 19295 | 1627 | 2880 | 1 s | 0.1 GB |
| `small` | 684866 | 23212 | 113354 | 16 s | 1.7 GB |
| `medium` | 6120834 | 195841 | 1028515 | 3 min | 14.4 GB |
| `large` | 17062107 | 716232 | 2848230 | 22 min | 27.1 GB |

Into a branch of gel, `large` took 6 h 42 min and 11.7 GB of memory. Over the REST API into a
reporter-trace on a sqlite file, the perf test `Test_HandsEachSizeToARunningReporter` of
writesynthetic, which reads everything back and compares it with the data in memory, took 4 min for
`small`, 30 min for `medium` and 1 h 13 min for `large`.

## An import with extractor-trace

The demo shows generated data. What the repositories of the product hold gets into a sqlite file
by extractor-trace, with the packages extractyaml, extractcode and extractmd, and the stack
`trace-live-sqlite` shows that file. extractyaml reads the yaml files, extractcode the code and its
tests, extractmd the md files; each finds in the storage what an earlier one wrote, so they are
named in this order. The four programs are built from the root of a checkout of trace:

    go build -o <dir>/extractor-trace ./extractor/cmd/extractor-trace
    go build -o <dir>/extractyaml ./extractor/cmd/extractyaml
    go build -o <dir>/extractcode ./extractor/cmd/extractcode
    go build -o <dir>/extractmd ./extractor/cmd/extractmd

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
        -plugin "$PWD/extractyaml" -plugin "$PWD/extractcode" -plugin "$PWD/extractmd"
    ./extractor-trace -config product.yaml -repo trace -lproject trace/reporter -t P050.0 \
        -plugin "$PWD/extractyaml" -plugin "$PWD/extractcode" -plugin "$PWD/extractmd"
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

## After a baseline

Every release and every library writes its data into the store of treporting itself (PROC_7). A
baseline does not start that itself: the store is the sqlite file of the stack `trace-live-sqlite`
on this machine, which no workflow of GitHub reaches. So after each baseline its import is started
by hand, into the file the stack reads, with the programs and the configuration of the section
above:

1. The configuration names the new library under the release it is delivered into, in `releases`,
   and its run in its head: a library of trace or connector in `product.yaml`, e.g.
   `trace/reporter: [P051.0, P051.1]`, a library of tools in `process-and-tools.yaml`, e.g.
   `tools: [T051.0]`. Both lie in `extractor/cmd/extractor-trace/configurations/` of trace. A
   release of specs-and-deploy-product or specs-and-deploy-process needs no line: its run reads
   every tag.
2. The four programs are built again from main of trace, and the configuration is written again with
   the line of the storage, naming the file the stack reads.
3. The headers of a real request say that enough requests are left: a run of
   specs-and-deploy-process alone takes most of the 5000 requests GitHub allows per hour.
4. One run per new library; a new release of a specs repository first, because it writes the
   releases the libraries are delivered into. From `<dir>`, e.g.:

        ./extractor-trace -config product.yaml -repo specs-and-deploy-product -t '*' \
            -plugin "$PWD/extractyaml" -plugin "$PWD/extractcode" -plugin "$PWD/extractmd"
        ./extractor-trace -config product.yaml -repo trace -lproject trace/reporter -t P052.0 \
            -plugin "$PWD/extractyaml" -plugin "$PWD/extractcode" -plugin "$PWD/extractmd"
        ./extractor-trace -config process-and-tools.yaml -repo tools -t T052.0 \
            -plugin "$PWD/extractyaml" -plugin "$PWD/extractcode" -plugin "$PWD/extractmd"

5. The stack reads the file per request, so it is not started again: the tab baselines of
   `http://localhost:8287/index.html` shows the new baseline, and `/api/v1/version` the counts.

## The MCP server

mcp-trace answers an assistant the questions the viewer answers a person, from the same
reporter-trace. It runs in two places, and in both it is reached through the viewer at `/mcp`.

**In the stack `trace-live-sqlite`.** `docker-compose.sqlite.yml` starts it as a third service,
mcp-trace in the container `mcp-trace-live-sqlite`, beside reporter-trace and viewer-trace. It has
no port of its own: the viewer hands `/mcp` on to it over the network of the stack. It is started
with

    /app/mcp-trace -http :8080 -host http://reporter-trace:8080 \
        -organization ${TRACE_ORGANIZATION:-treporting} \
        -viewer http://localhost:${TRACE_VIEWER_PORT:-8087}/app-trace.html

`-host` is the reporter it asks, `-organization` the organization every call is asked for,
treporting where `TRACE_ORGANIZATION` names none, and `-viewer` the page it tells the assistant to
open. With the ports of the import above it answers at `http://localhost:8287/mcp`.

**In the demo image.** `deploy/container/` of trace builds one image with all three: nginx on the
public port, reporter-trace and mcp-trace on the loopback, reachable only through nginx. mcp-trace
is started with `-http 127.0.0.1:8090 -host http://127.0.0.1:8080 -organization organization-1`,
the organization of every size of generated data. The container does not know its public address,
so `-viewer` comes from the environment: `VIEWER_URL`, or else the external url the host hands in
as `RENDER_EXTERNAL_URL` with `/app-trace.html` added. With neither, the assistant is told there is
no viewer. The image answers at `/mcp` of its address.

An assistant is pointed at it by that url, over HTTP. For Claude Code:

    claude mcp add --transport http trace http://localhost:8287/mcp

Where the demo asks for a password, the assistant sends it as a header:

    claude mcp add --transport http trace https://<address>/mcp \
        --header "Authorization: Basic $(printf '%s:%s' "$DEMO_USER" "$DEMO_PASSWORD" | base64)"

## The demo on render

The public demo is the web service `cm-demo` on render, at `https://cm-demo.onrender.com`. It runs
the image `ghcr.io/treporting/cm-demo:latest`, the demo image of trace, `deploy/container/`.

render does not build the image and does not pull it when it is pushed. A new image gets there by
hand, in four steps.

1. Build it from main of trace, from the root of a checkout, with the three stamps:

       docker image build -t cm-demo -f deploy/container/Dockerfile \
         --build-arg REVISION=$(sh reporter/cmd/reporter-trace/revision.sh) \
         --build-arg BUILT=$(date -u +%Y-%m-%dT%H:%MZ) \
         --build-arg VIEWER_BUILD=$(git rev-list --count HEAD) .

   and run it as render will, with the memory of a free instance, before it leaves the machine:

       docker run --rm -p 8389:10000 --memory 512m -e PORT=10000 \
         -e RENDER_EXTERNAL_URL=https://cm-demo.onrender.com cm-demo

   `http://localhost:8389/api/v1/version` answers the revision, and `data` turns from `pending` to
   `mem=small` once the data are generated; `/mcp` answers an `initialize`.

2. Tag and push it, logged in to ghcr with a token that has `write:packages`, e.g. with
   `gh auth token | docker login ghcr.io -u <user> --password-stdin`:

       docker image tag  cm-demo ghcr.io/treporting/cm-demo:latest
       docker image push ghcr.io/treporting/cm-demo:latest

3. In render's dashboard, at the service `cm-demo`: Manual Deploy -> Deploy latest reference.
   render pulls the image when it deploys, not when it is pushed.

4. Check that the demo runs what was built:

       curl -s https://cm-demo.onrender.com/api/v1/version

   answers the revision of step 1, and `https://cm-demo.onrender.com/mcp` answers.

The environment the image reads:

| Variable | Set by | What it does |
|---|---|---|
| `PORT` | render | the port nginx listens on; 80 where none is named |
| `DEMO_USER`, `DEMO_PASSWORD` | the dashboard | a password in front of the pages, `/api` and `/mcp`; none unless both are set |
| `RENDER_EXTERNAL_URL` | render | the public address, from which mcp-trace learns where the viewer is |
| `VIEWER_URL` | the dashboard | the viewer's page told to the assistant, in place of the one above |
| `SYNTHETIC` | the dashboard | the size of the data generated at start, `small` where none is named |
| `GOMEMLIMIT` | the dashboard | the memory the reporter keeps under; three quarters of the container's where none is named |

Its MCP server answers at `https://cm-demo.onrender.com/mcp`, as above.

A free instance has 512 MB. Measured with that limit on 2026-12-17: the demo runs, 10 heavy tool
calls at once answer in 1 to 3 seconds, and of 20 at once 8 run into the 30 seconds mcp-trace waits
for the reporter.

## The source systems: reporter-connector and viewer-connector

viewer-connector shows what a source system holds, as its connector reads it; reporter-connector
answers it and keeps the systems added, with their access. Both run as two images, started together
as the stack `connector` by `docker-compose.yml` at the root of connector:

| Container | Port on the host | Inside | What it is |
|---|---|---|---|
| `viewer-connector` | 8097, `CONNECTOR_VIEWER_PORT` | 80 | nginx with the pages; hands `/api` on to `reporter-connector:8080` |
| `reporter-connector` | 8096, `CONNECTOR_API_PORT` | 8080 | the api, `/api/v1` |

The systems and their access are kept encrypted with `PGP_PASSPHRASE`, and the viewer sends a system
encrypted with it. The stack does not start without it; it comes from the environment or from `.env`
beside `docker-compose.yml`, which git does not track:

    PGP_PASSPHRASE=...

The systems added lie in `/app/data/systems.json.pgp` of reporter-connector, in the volume
`connector-systems`: they stay when a container is built anew or restarted.

From the root of a checkout of connector, with the three variables that say what is built, as for
trace:

    REVISION=$(git rev-parse --short HEAD) \
    BUILT=$(date -u +%Y-%m-%dT%H:%MZ) \
    VIEWER_BUILD=$(git rev-list --count HEAD) \
    docker compose up -d --build

The viewer is opened at http://localhost:8097/index.html; Configure the systems adds one. Whether the
api answers, and which build it is:

    curl -s http://localhost:8097/api/v1/health
    curl -s http://localhost:8097/api/v1/version

To stop the two, and to stop them and remove the systems kept:

    docker compose down
    docker compose down -v

## Which build is running

The foot of the viewer, bottom left, reads `v<count>.<revision>`: the number of commits the viewer
was built from, and the revision reporter-trace answers. Both can be read without a browser:

    curl -s http://localhost:8087/api/v1/version
    curl -s http://localhost:8087/trace.js --compressed | grep -oE '.{6}v[0-9]+.{6}'

The first answers the revision, the time of the build, the source of the data and the number of
objects of each kind; the second the number in the bundle, `v551.` for a viewer built at the 551st
commit.

## The tests against each store

The tests of trace run against the store they are written for: memory, sqlite or gel. The CI runs
the tests against memory and sqlite on every push, with the tag `unit` of build.yml. No run sets the
tag `roundtrip`, so the tests against gel run by hand only.

### storage=mem

The tests that generate their data, e.g. `tiny` or `small`, and read it in memory: in generator,
storage, reporter/model, reporter/routers and reporter/cmd/reporter-trace. From trace:

    go test -race -tags unit ./...

### storage=sqlite

The tests that write a sqlite file of their own into the temporary folder of the test and read it
back: in storage, storage/sqlstore, storage/rest, extractor/extract and reporter/routers.
The call of storage=mem runs them too; nothing has to exist beforehand.

### storage=gel

Behind the tags `integration` and `roundtrip`, in storage, extractor/extract and
reporter/routers. They need the gel instance, the docker container `gel`, with a branch of their
own. Without `-gel-options` and `-gel-branch` they skip themselves. From trace, e.g. with the
branch `test`:

1. The branch is created empty, and the schema of `storage/default.gel` is applied to it:

        docker exec gel mkdir -p /tmp/test/dbschema
        docker cp storage/default.gel gel:/tmp/test/dbschema/default.gel
        docker exec gel sh -c 'printf "[instance]\nserver-version = \"7\"\n" > /tmp/test/gel.toml'
        docker exec -w /tmp/test gel gel --tls-security insecure -H localhost -P 5656 --user admin \
            branch create --empty test
        docker exec -w /tmp/test gel gel --tls-security insecure -H localhost -P 5656 --user admin \
            -b test migration create --non-interactive
        docker exec -w /tmp/test gel gel --tls-security insecure -H localhost -P 5656 --user admin \
            -b test migrate

2. The options file names the instance as the host reaches it, without a password, e.g.
   `<dir>/gel-test.json`:

        {"host":"localhost","port":5657,"user":"admin","branch":"test"}

3. The tests run one package after another, with `-p 1`. Each package empties the branch and
   writes it, and `go test` runs packages at the same time: without `-p 1` two of them write the
   one branch at once and fail, e.g. with `gel.NoDataError: zero results` or `503 the storage
   cannot be written`. A branch of its own for each package, one call each, works as well.

        go test -p 1 -count=1 -tags integration,roundtrip \
            ./storage ./extractor/extract ./reporter/routers \
            -skip 'Test_ReadHierarchy_|Test_ReadRoots_|Test_BranchRoots_|Test_ReadScopeLibrary_|Test_TestresultsCarry' \
            -args -gel-options <dir>/gel-test.json -gel-branch test

4. Every test empties what it writes first, except five of storage that only read: on an empty
   branch they fail, e.g. with `the branch holds no hierarchy`, which is why step 3 skips them.
   They pass on the data `Test_RoundTrip` leaves on the branch:

        go test -count=1 -tags integration,roundtrip ./storage -run 'Test_RoundTrip$' \
            -args -gel-options <dir>/gel-test.json -gel-branch test
        go test -count=1 -tags integration,roundtrip ./storage \
            -run 'Test_ReadHierarchy_|Test_ReadRoots_|Test_BranchRoots_|Test_ReadScopeLibrary_|Test_TestresultsCarry' \
            -args -gel-options <dir>/gel-test.json -gel-branch test

5. The branch is dropped:

        docker exec gel gel --tls-security insecure -H localhost -P 5656 --user admin \
            branch drop test --non-interactive
        docker exec gel rm -rf /tmp/test

## Change history

| Version | Date | Change | Reason | By |
|---|---|---|---|---|
| 1.1.1 | 2026-12-15 | - | #202 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 2.1.1 | 2026-12-15 | the viewer is opened at index.html | #204 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 3.1.1 | 2026-12-15 | An import with extractor-trace | #206 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 4.1.1 | 2026-12-16 | the build stamps in the commands of trace-live-sqlite | #215 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 5.1.1 | 2026-12-16 | An import with extractor-trace: the requests and times as measured, the runs of connector | #217 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 6.1.1 | 2026-12-18 | The MCP server; The demo on render | #225 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 7.1.1 | 2026-12-18 | The demo on render: the image of trace, the four steps of a deploy with their commands | #226 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 8.1.1 | 2026-12-18 | The source systems: reporter-connector and viewer-connector as the stack connector | connector#92 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 9.1.1 | 2026-12-20 | After a baseline: its import by hand, as long as the store is local | #262 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 10.1.1 | 2026-12-23 | The tests against each store: memory, sqlite, gel, and gel one package after another | #295, #297 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 11.1.1 | 2026-12-23 | The tests against each store: all five tests that only read pass on the data of Test_RoundTrip | trace#407 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 12.1.1 | 2026-12-25 | Which build is running: the bundle of the viewer is trace.js | #314 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 13.1.1 | 2026-12-26 | Generated data in a store: writesynthetic, the time of each size; the stack trace-mem-sqlite | trace#451 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 14.1.1 | 2026-12-30 | An import with extractor-trace, After a baseline, the tests against each store: the three programs extractyaml, extractcode and extractmd | #339 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
