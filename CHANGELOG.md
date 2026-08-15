# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.1] - 2026-08-15

### Changed

- Bumped base64 to 0.23, the version the rest of the Pimalaya libraries already used. It is an internal encoding detail here, so nothing changes in the API; a consumer pulling io-m2dir next to io-imap or io-http resolves one copy of it instead of two.

## [0.2.0] - 2026-07-16

### Added

- Added a `soft_delete` option to `M2dirEntryDeleteOptions`.

  When set to `Some(flags)`, `M2dirEntryDelete` keeps the entry on disk and adds the given flags to its `.meta/<id>.flags` sidecar instead of removing it; `None` preserves the previous hard-delete behaviour.

### Changed

- Moved the shared types out of the retired `types` modules into their family module: `M2dir` is now at `m2dir`, `M2dirEntry` and `M2dirFullEntry` at `entry`, `M2dirFlags` at `flag`.

  Import paths change accordingly (`m2dir::types::M2dir` becomes `m2dir::M2dir`, and so on); the coroutine submodules (`m2dir::create`, `entry::store`, `flag::add`…) are unchanged.

- Renamed `ParseFilenameError` to `M2dirEntryParseError` and `LoadM2dirError` to `M2dirLoadError` so every public item carries the crate prefix.

### Removed

- Made the `.m2store`, `.m2dir` and `.delivery` marker constants crate-private, and removed the public `entry::utils` and `m2dir::utils` helper modules.

## [0.1.0] - 2026-06-05

### Added

- Added the `M2dirCoroutine` trait mirroring `core::ops::Coroutine`.

  Composed of `Yield` and `Return` associated types plus a two-variant `M2dirCoroutineState<Y, R>` (`Yielded(Y)` / `Complete(R)`). Every coroutine picks the shared `M2dirYield` enum (filesystem `Wants*` requests plus `WantsPid` / `WantsRandom`) and is fed back via the matching `M2dirArg` enum.

- Added I/O-free `M2dirCreate` coroutine.

  Creates the m2dir folder, its `.meta` sub-directory and the `.m2dir` marker file.

- Added I/O-free `M2dirDelete` coroutine.

  Recursively removes an m2dir.

- Added I/O-free `M2dirList` coroutine.

  Walks the m2store tree depth-first and surfaces every directory carrying a `.m2dir` marker; nested m2dirs are supported.

- Added I/O-free `M2dirEntryStore` coroutine.

  Follows the m2dir delivery protocol: writes to a temporary file first, then atomically renames into `<date>,<checksum>.<nonce>`.

- Added I/O-free `M2dirEntryGet` coroutine.

  Locates an entry by id and validates the checksum embedded in the filename against the file contents.

- Added I/O-free `M2dirEntryList` coroutine.

  Returns every confirmed entry inside an m2dir, skipping dotfiles and filenames that do not match the spec.

- Added I/O-free `M2dirEntryDelete` coroutine.

  Removes the entry file and every sibling `.meta/<id>*` metadata file.

- Added I/O-free `M2dirFlagAdd` coroutine.

  Merges flags into the `.meta/<id>.flags` sidecar (one flag per line, deterministic alphabetical order).

- Added I/O-free `M2dirFlagRemove` coroutine.

  Subtracts flags from the sidecar and deletes the file when the remainder is empty.

- Added I/O-free `M2dirFlagSet` coroutine.

  Replaces the sidecar, or deletes it when the new set is empty.

- Added the `M2dirPath` / `M2dirStore` / `M2dir` type hierarchy.

  `M2dirPath` is the `/`-separated path used by both m2dir and m2store. `M2dirStore` wraps the store root and resolves logical folder names to on-disk paths via the m2dir spec's percent-encoding. `M2dir` wraps a single m2dir directory and derives entry / metadata / temporary filenames.

- Added the `client` cargo feature (default) enabling `M2dirClient`.

  Standard, blocking client backed by `std::fs` that drives any standard-Yield coroutine to completion, with `read_entries_par` for parallel reads via `std::thread::scope`. When the feature is off the `Date:` header parser falls back to a private no_std implementation so date prefixes are still computed in pure no_std builds.

[unreleased]: https://github.com/pimalaya/io-m2dir/compare/v0.2.1..HEAD
[0.2.1]: https://github.com/pimalaya/io-m2dir/compare/v0.2.0..v0.2.1
[0.2.0]: https://github.com/pimalaya/io-m2dir/compare/v0.1.0..v0.2.0
[0.1.0]: https://github.com/pimalaya/io-m2dir/compare/root..v0.1.0
