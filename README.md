# CEDAR Libraries

[![CI](https://github.com/metadatacenter/cedar-libraries/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/metadatacenter/cedar-libraries/actions/workflows/ci.yml)

This repository contains a Maven POM for building all shared CEDAR Java libraries.

## Development

Requires Java 21. From a configured CEDAR workspace, build the libraries with `cedarcli build libraries`
(or the full Java stack with `cedarcli build java`), or run `./mvnw verify` directly after installing
`cedar-parent`.

Setup, build, test, and dependency instructions are maintained in the
[CEDAR backend runbook](https://github.com/metadatacenter/cedar-development/blob/develop/ops/BACKEND-RUNBOOK.md).

## Questions

If you have questions about this repository, please subscribe to the [CEDAR Developer Support
mailing list](https://mailman.stanford.edu/mailman/listinfo/cedar-developers).
After subscribing, send messages to cedar-developers at lists.stanford.edu.
