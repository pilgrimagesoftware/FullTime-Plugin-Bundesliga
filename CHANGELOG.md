
## [0.1.0] - 2027-01-01


### Added

- Implement Bundesliga reference plugin (#3)

- Adopt localized display name manifest fields


### Documentation

- Propose bundesliga-reference-plugin change

- Point README and security policy at GitHub Releases


## [Unreleased]

### Added

- Scaffold the crate: transport shim (`Fetcher` seam plus `openligadb`-endpoint-matching
  URL builders), schema mapping from `openligadb` types to the canonical
  `fulltime-plugin-api` schema, plain-function data-provider operations, and the plugin
  manifest
- Wire the `data-provider` interface up to a real WASM component export
  (`fulltime_plugin_api::Guest`/`export!`) and route requests through the host `fetch`
  capability via `fulltime_plugin_api::host_fetch`, now that
  `fulltime-plugin-api`'s `add-host-fetch-capability` change defines both

### Documentation

- Add CI/release workflows, dependabot, CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, RELEASING, AGENTS, and README
