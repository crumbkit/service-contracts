# service-contracts

This project helps programs in different repositories change without breaking
each other. A service contract is a document or an API that one program
publishes and a program in another repository reads.

The checks belong in the tools below. This repository holds only this
description, and it has no release.

## What is built first

The first of these checks exists, and no crumbkit repository runs the second
yet:

- **JSON documents of command-line tools.** `crumbkit-test`, the test crate of
  [crumbkit](https://github.com/crumbkit/crumbkit), has had a check since
  0.8.0, `check_released_shapes`, that compares each document's JSON Schema
  with its released copy. A released document may gain an optional field.
  Removing a field or changing its type fails the check, unless the document
  takes a new version id. A format whose readers refuse unknown fields may not
  change at all under its id.
- **OpenAPI documents of servers.** A server's CI will run
  [oasdiff](https://github.com/oasdiff/oasdiff) on each pull request, and
  compare the OpenAPI document with the one on the main branch.

`crumbkit-test` also has `check_schema_goldens`, which fails when a schema
differs from its saved copy. It does not say whether the difference breaks a
reader.

## Intended breaks

The pull request that makes an intended break also adds an entry to the
check's ignore file, which for `check_released_shapes` is
`tests/released-breaks.json`. The entry has a date and the reason, so the
break is reviewed with the change that causes it.

## Consumers

A schema check on the producer cannot show that a consumer reads the document
correctly. Each consumer should therefore run the real producer in its own
contract tests. The plan is to run those tests on a schedule against the
producer's latest release and its main branch.

The `contracts` feature of `crumbkit-test` already checks a consumer's saved
examples against a pinned copy of the producer's schema.

## Version ranges

Consumers do not declare which contract versions they accept. When a second
pair of repositories needs version ranges, consumers will declare them in
`mxv.toml`, the file in which
[mxv](https://github.com/crumbkit/multiverse) reads what a repository needs
and provides. A need in that file can name a contract today, and it has no
field for a version range.

## What is not being built

- a manifest standard or a `service-contracts.json` file
- a catalogue of services
- a GitHub Action
- a Rust crate in this repository
- a projection to Backstage

## Licence

Licensed under either of Apache License 2.0 or MIT, at your option.
