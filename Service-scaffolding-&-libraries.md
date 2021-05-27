## Introduction

In the spirit of [service-template-node](https://github.com/wikimedia/service-template-node), we propose a collection of language-specific scaffold projects, and accompanying libraries. Unlike [service-template-node](https://github.com/wikimedia/service-template-node), these scaffolds would be a one-time copy, without expectation of ever being merged with the source repository.  They would serve as stubs, demonstrating project layout, convention, and best-practice.  Any standardized functionality would be implemented in language-specific libraries, imported and periodically updated like any other dependency.

## Naming

In the interest of consistency and ease of discoverability, we propose a standardized naming convention for scaffold and service library projects:

`service-scaffold-{lang}`

`servicelib-{lang}`

## Build, test, etc

In the interest of consistency, we propose that all scaffold projects (and subsequently, all implemented services) have a `Makefile` (even if it simply wraps another build system).  The following targets _must_ exist:

| target | description |
| ------ | ------------|
| `all` (default) | Optionally execute any steps necessary to generate and/or build artifacts for deployment |
| `test` | Should run tests that do not require setup/connectivity to external systems |
| ... | |

## Pipeline

`.pipeline/blubber.yaml`

## Readiness

Every service should provide a standard endpoint for testing "readiness".  The response should be a JSON object with version/build metadata.

`GET /healthz`

```json
{
  "version": "1.0.0",
  "build_date": "2021-05-27T11:58:25-05:00",
  "build_host": "build.wmnet"
}
```

_TODO: We should have a schema for this._

## Metrics

Every service should provide Prometheus metrics using a standard endpoint.

`GET /metrics`

## References

[Services standard libraries](https://docs.google.com/document/d/1zlyPgNSn027_a-0zNdl1sVPve4o3VCYDXezOwOF2pnQ/edit#)