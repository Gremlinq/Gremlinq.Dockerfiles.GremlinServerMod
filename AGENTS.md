# Gremlinq.Dockerfiles.GremlinServerMod - Agent Instructions

## Repository Overview

A slightly modded Apache TinkerPop Gremlin Server image that behaves a bit more like AWS Neptune. It is published as
`ghcr.io/gremlinq/gremlin-server-mod` and used by the ExRam.Gremlinq test suite (`UseGremlinServerModContainer(...)` in
`ExRam.Gremlinq.Support.TestContainers`, e.g. `test/Providers.GremlinServer.Tests/StringIdIntegrationTests.cs` and
`AirRoutesTests.cs`, default tag `3`).

There is no code: just a `Dockerfile` on top of `tinkerpop/gremlin-server:<version>` that copies three files over the defaults.

| File | Change against the stock image |
|------|---------------------------------|
| `conf/tinkergraph.properties` | `TinkerTransactionGraph` with `STRING` id managers for vertices, edges and vertex properties (Neptune-like string ids) |
| `conf/gremlin-server.yaml` | `StandardOpProcessor` with `maxParameters: 64` (more bindings), GraphSON 3 + GraphBinary serializers, `gremlinPool: 1` |
| `scripts/empty-sample.groovy` | Binds `g` with `ReferenceElementStrategy` |

## Versioning and Release

- The image version follows the TinkerPop version. `version.json` (Nerdbank.GitVersioning) holds it, and the `FROM` line in
  `Dockerfile` must name the same version. Bump both together, in a commit titled like the history (`-> 3.7.7`).
- When bumping, diff the new upstream `conf/gremlin-server.yaml`, `conf/tinkergraph.properties` and
  `scripts/empty-sample.groovy` against the files here and carry the upstream changes over; keep only the deliberate
  modifications listed above.
- Every push to `main` runs `.github/workflows/build.yml`: it builds the image and pushes it to GHCR with the tags
  `<major>`, `<major>.<minor>`, `<major>.<minor>.<build>` (and the prerelease/height variants), then tags the commit.
  A push to `main` is therefore a release; confirm before pushing.

## Validation

There are no tests here. Build the image locally and run it before pushing:

```bash
docker build -t gremlin-server-mod:local .
docker run --rm -p 8182:8182 gremlin-server-mod:local
```

The real check is the ExRam.Gremlinq test suite against the new image (string-id and AirRoutes integration tests).
