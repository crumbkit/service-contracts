# service-contracts

A standard form in which each service publishes the contracts it provides
and the contracts it consumes from other services.

- The spec is a versioned JSON Schema for `service-contracts.json`, the
  manifest each repository keeps at its root.
- A catalogue file maps service identifiers to repositories.
- A GitHub Action validates a manifest and warns on a provider's pull
  request when a change would break a consumer.
- A Rust crate is the reference implementation, including a projection to
  Backstage's `catalog-info.yaml`.

Licensed under either of Apache License 2.0 or MIT, at your option.
