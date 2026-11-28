# Changelog

All noteable changes to this project will be documented in this 
file.

This format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [0.1.0] - 2026-07-19

### Added
- Initial project setup with CI workflow (#1)
- Core depdencencies: `notify-debouncer-full`, `clap`, `serde`, 
  `toml` (#3)
- Config file parsing via `.watchr.toml` with `WatchrEntry` and
  `WatchrConfig` structs (#4)
- CLI interface with `--dir`, `--ext`, `--cmd`, and `--config` 
  flags (#4)
- File watcher core: watch mutliple paths, filter by extension,
  debounce rapid changes, run command on change (#6)
- Graceful shutdown on Ctrl+C (#7)
- `watchr init` command to generate a `.watchr.toml` template (#9)
- Config file resolve that walks up the directory tree from a 
  starting point (#11)
- Full orchestration in `main`: CLI parsing, config resolution,
  directory validation, and watcher startup (#15)
- README with installation, configuration and usage documentation
  (#19)
- Inline documentation for all modules, structs, enums, and 
  functions (#20)

### Changed
- Command output formatting: replaced raw debug output with 
  readable success/failure status, exit codes, and formatted
  stdout/stderr (#23)

[0.1.0]: https://github.com/mg4603/watchr/releases/tag/v0.1.0


## [0.2.0] - 2026-11-29

### Added 
- `--verbose` / `-v` flag for configurable log verbosity (#56)
- `watchr init` now refuses to overwrite existing config and preserves
  file contents on conflict
- `run_watch` accepts a writer, enabling testable output (#57)
- Typed errors for channel disconnect (`ChannelDisconnected`) and write
  failure (`WriteError`) in the event loop (#57)
- Config validation: empty `dirs` in  watcher entry (`EmptyWatchDirs`),
  missing entries (`NoWatcherEntriesProvided`), directory not found
  (`DirNotFound`) (#57)
- `resolve_config_path` handles explicit file paths and relative paths
  via `canonicalize` (#61, #62)
- Library target (`src/lib.rs`) enabling doc tests and a stable public 
  API boundary (ADR-0003)
- Integration test suite covering CLI mode, config mode, config path arg,
  init, shutdown, and error cases
- `tracing-test` as a new dev dependency for log-level assertions


### Changed
- `WatchrEntry` renamed to `WatcherEntry`; `WatchrConfig` to `WatcherConfig`
- `find_config_file` renamed to `resolve_config_path`
- `--ext` now parsed by clap via `value_delimiter` instead of manual 
  splitting (#57)
- `to_entry` and `config_path` moved from `Commands` to new `WatchArgs` 
  struct; `is_init` removed (#68)
- Config resolution, validation, and reading moved from `main.rs` into
  `config.rs` (#56)
- Tracing initialization moved to `tracing.rs` (#56)
- `main.rs` reduced to thin binary entry point
- `max_width` widened to 74, `use_small_heuristics = "Max"` in 
  `rustfmt.toml`
- `tempfile` moved to dev-dependencies

### Fixed
- `resolve_config_path` no longer ignores the filename when a filepath
  is passed (#61)
- `resolve_config_path` no longer silently fails on relative paths (#62)
- `send_command` logs a warning on channel failure instead of silently 
  discarding (#57)
- `open_new` return `Io` error (not `FileAlreadyExists`) when a directory
  path is passed

[0.2.0]: https://github.com/mg4603/watchr/compare/v0.1.0...v0.2.0
