## Introduction

## Naming

`service-scaffold-{lang}`

`servicelib-{lang}`

## Build, test, etc

All scaffold projects should have a `Makefile` (even if it simply wraps another build system).  The following targets must exist:

| target | description |
| ------ | ------------|
| `all` (default) | |
| `test` | Should run tests that do not require setup/connectivity to external systems |

## Pipeline

`.pipeline/blubber.yaml`

## Readiness

`GET /healthz`

## Metrics

`GET /metrics`