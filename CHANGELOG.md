# Changelog

## Unreleased

### Changed

- `MKD` now rejects paths that already exist, including files, explicit or
  implicit directories, and the FTP root. Failed or inconclusive metadata probes
  return errors instead of being treated as absent. Accounts need `stat` access,
  and `list` access when `dir_stat` cannot establish absence; write-only
  credentials can call `Operator::create_dir` directly.
- Documented standalone use with the published `opendal` 0.60 API, including
  compatibility versions and URI registration for facade and split-crate setups.

### Fixed

- Restored metadata timestamp conversion against the published `opendal` 0.60
  API.
