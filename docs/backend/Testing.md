# Testing Strategy

## Overview

The backend has automated test coverage, built on **xUnit**, in the
dedicated `WasteWise.Api.Test` project. Tests are split between unit
tests and integration tests, each targeting a different level of the
application.

## Unit Tests

Unit tests cover the calculation engines described in the Analysis
Engine page: financial indicators, feasibility index, resource
recovery potential, and related conversions.

They run in isolation, without a database or a running API, exercising
the calculation logic directly.

## Integration Tests

Integration tests exercise the application through a real, running
instance of the API rather than the Microsoft in-process test
server.

`LocalApiFixture` starts the API against a **local PostgreSQL
database**, so these tests cover the full request pipeline: routing,
authorization, controller, service, and database, end to end.

Alongside the local suite, `RemoteApiFixture` and the associated smoke
tests run against the **production API and database**. These verify
that the deployed environment itself is healthy and reachable, rather
than just the local build.

## Report Tests

The report generation tests go a step further than asserting on output
bytes: they generate an actual PDF file, written to disk, meant to be
opened and reviewed by hand to confirm the report looks correct. This
complements the automated calculation checks with a manual visual
check of the final deliverable.

## Running
Tests can be executed:

- From the IDE.
- With `dotnet test`.
- From the CI/CD pipeline.

## Summary

Together, these layers give the backend confidence at three levels:

- Correctness of individual calculations (unit tests).
- Correctness of
the full API against a real, locally running instance (local
integration tests), and health of the live production environment
(remote smoke tests).
- Report output additionally verified by hand.


