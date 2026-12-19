# Renamer

Renames files by replacing umlauts, sanitizing special characters, and prefixing the
current date (`YYYY-MM-DD`).

For example, `Ärzte überweisung (1).pdf` becomes `2026-12-19_Aerzte_ueberweisung_1_.pdf`.
If the filename already starts with today's date, it is not prefixed again.

## Download

Prebuilt binaries and the macOS app can be downloaded from the
[releases page](https://github.com/pewpeo/renamer/releases/latest).

## Usage

### Droplet app (macOS)

Build the `Renamer` app with `./platybus.sh` (requires Platypus), then drop files or
folders onto it.

### Command line

```sh
cargo run -- <FILE>...
```

Or build a release binary:

```sh
cargo build --release
./target/release/renamer-rust <FILE>...
```

## Rules

- Umlauts are transliterated: `ä` → `ae`, `ö` → `oe`, `ü` → `ue`, `Ä` → `Ae`,
  `Ö` → `Oe`, `ß` → `ss`.
- Whitespace, punctuation, path separators, non-ASCII characters, and consecutive
  hyphens are replaced with `_`. Single hyphens are preserved.
- The current local date is prepended as `YYYY-MM-DD_` unless the filename already
  starts with it.
- The file extension and directory are preserved.

## Development

Requires a Rust toolchain with Rust 2024 edition support.

```sh
cargo build
cargo test
cargo lint
```

## Releasing

See [RELEASING.md](RELEASING.md).
