# environment_contract

[![check](https://github.com/partsfoundry/environment_contract/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/partsfoundry/environment_contract/actions/workflows/ci.yml?query=branch%3Amain)
[![proofs](https://github.com/partsfoundry/environment_contract/actions/workflows/proofs.yml/badge.svg?branch=main)](https://github.com/partsfoundry/environment_contract/actions/workflows/proofs.yml?query=branch%3Amain)
[![license](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](https://github.com/partsfoundry/environment_contract#license)
[![minimum Rust version](https://img.shields.io/badge/rust-1.88%2B-blue.svg)](https://github.com/partsfoundry/environment_contract/blob/main/Cargo.toml)

> This crate moved to the module `moho_abi::environment` in [nifeos/moho_abi](https://github.com/nifeos/moho_abi).
> This repository is archived, and no change lands here.

The read-only page that carries a process's time zone, locale and terminal type, and the rules for
writing and reading it. `no_std`, no dependencies, no system calls. The program that starts a
process writes the page, and the process's start-up code reads it. They share this one definition,
so they cannot drift.

A value reaches the page only as a member of a closed list. The writer refuses anything else, and
the reader answers only a member, so a page some other writer produced cannot hand a program an
arbitrary string such as a password.

## The page

The page is 107 bytes (`PAGE_CONTENT_BYTES`). It starts with the 8-byte magic `ENVCONF1`. Then each
of `TZ`, `LANG` and `TERM` takes one length byte and a fixed field of 40, 24 and 32 bytes. The
`*_OFFSET_BYTES` constants give where each one starts.

- Write with `PageBuilder`. Each setter (`time_zone`, `locale`, `terminal_type`) takes any `&str`
  and returns `Err(Error)` for a value outside its list. It keeps the list's own member, so the
  builder borrows nothing from its caller. `build` returns the page's bytes, and `build_into`
  writes them into a frame the caller holds. Both are `const fn`. A key never set stays zero.
  `Error` is `#[non_exhaustive]`, so a `match` on it needs a wildcard arm.
- Read with `ConfigurationView::read`, which borrows the page's bytes and is safe. It refuses a
  page that does not start with the magic with `ReadError::ForeignMagic`, and one whose magic
  differs only in its version digit with `ReadError::OtherVersion`. `ConfigurationView` also
  implements `TryFrom<&[u8]>`, which reads the first 107 bytes of a slice such as a whole frame.
  A reader that holds only a pointer to a mapped page uses `ConfigurationPage`, whose `new` is
  `unsafe` because it takes a raw pointer, and whose `view` reads the page as `read` does.
- Each accessor of a `ConfigurationView` returns `None` for a key never set, for a length byte
  past its field and for a value outside its list. Otherwise it returns the list's own string,
  never bytes borrowed from the page. No input makes a reader panic.
- `INTERFACE_ID` is 13, `VERSION` is 1.0 (`1 << 16`) and `MAGIC` is `ENVCONF1`. `VERSION` is a
  pair: the breaking part in the high half, whose digit the magic carries, and the additions part,
  held at zero. Any change a peer can see, a new list member included, raises the breaking part and
  the magic's digit together, never the number.

## EXAMPLES

```rust
use environment_contract::{ConfigurationView, Error, PageBuilder};

fn main() -> Result<(), Box<dyn core::error::Error>> {
    let page = PageBuilder::new()
        .time_zone("America/Los_Angeles")?
        .locale("en_US.UTF-8")?
        .terminal_type("xterm-256color")?
        .build();

    let read = ConfigurationView::read(&page)?;
    assert_eq!(read.time_zone(), Some("America/Los_Angeles"));
    assert_eq!(read.locale(), Some("en_US.UTF-8"));
    assert_eq!(read.terminal_type(), Some("xterm-256color"));

    assert_eq!(
        PageBuilder::new().time_zone("definitely-not-a-timezone"),
        Err(Error::UnknownTimeZone),
    );
    Ok(())
}
```

## The lists

The lists are `domain::KNOWN_TIME_ZONES`, `KNOWN_LOCALES` and `KNOWN_TERMINAL_TYPES`. They are
short on purpose. They are not the full Internet Assigned Numbers Authority (IANA), glibc or terminfo databases, and compiling those in
would be a dependency decision. A constant assertion fails the build when a member outgrows its
field. A lookup is exact: the setters refuse `utc` and `en_US.utf8`, so a caller that holds a loose
spelling maps it to the list's own spelling first.

| To do this | Change |
|---|---|
| Add a zone, locale or terminal type | A pull request that adds the member to its list and names the real IANA, glibc or terminfo entry. It must fit the field's maximum, and it raises `VERSION`'s breaking part and the magic's digit. |
| Add a fourth key | A new field, with `VERSION`'s breaking part and the magic's digit raised. |

## What is proven

Three Kani harnesses in `src/verification.rs` prove the reader. Each has a falsification patch in
`falsifications/` that turns it red.

| Harness | Property | Falsification patch |
|---|---|---|
| `verification::field_bytes_never_panics_for_any_length_byte` | a length byte past its field reads as absent and never panics, including a length byte of 255 on the last field | `verification.field_bytes_never_panics_for_any_length_byte.patch` |
| `verification::an_accessor_answers_only_the_member_its_field_holds` | for any page at all, `read` accepts it only when it carries the magic, and an accessor then answers `None` or a member of its list, and a member only when the field holds exactly that member | `verification.an_accessor_answers_only_the_member_its_field_holds.patch` |
| `verification::read_refuses_exactly_a_page_without_the_magic` | for any first eight bytes, `read` answers `ForeignMagic` exactly when the first seven differ from the magic's, `OtherVersion` with the digit exactly when only the eighth does, and accepts the page otherwise | `verification.read_refuses_exactly_a_page_without_the_magic.patch` |

The reader compares a field's bytes with each member over the member's own length, rather than
decoding them as UTF-8, so the second harness takes a fully symbolic page. It ran in about six
minutes and 2.2 gigabytes of memory on a shared 80-core host.

That a built page reads back as the members it was given is a host test,
`every_member_round_trips_through_the_safe_reader`. The lists are finite, and the test writes and
reads every member of every list, so it covers every input. A Kani harness over a symbolic member
did not finish in under seven minutes, and adds nothing the exhaustive test lacks.

## Building and testing

```sh
cargo test
rustup target add x86_64-unknown-none aarch64-unknown-none-softfloat riscv64imac-unknown-none-elf
cargo build --lib --target x86_64-unknown-none
cargo build --lib --target aarch64-unknown-none-softfloat
cargo build --lib --target riscv64imac-unknown-none-elf
```

### Running the proof

Install Kani first: run `cargo install --locked kani-verifier --version 0.68.0`, then `cargo kani
setup`. Setup downloads a model checker and the Rust toolchain that Kani pins, so it needs
network access. Then run the harness:

```sh
cargo kani
```

A passing run prints warnings that mean nothing, among them `use of an unstable feature` for
`register_tool`. The answer is the last line, `Complete - 3 successfully verified harnesses, 0
failures, 3 total.`

### Running a falsification patch

Apply a patch, confirm its proof fails, then undo it with the same patch reversed. For the first
harness:

```sh
patch -p1 --no-backup-if-mismatch < falsifications/verification.field_bytes_never_panics_for_any_length_byte.patch
cargo kani --harness verification::field_bytes_never_panics_for_any_length_byte --exact
patch -R -p1 --no-backup-if-mismatch < falsifications/verification.field_bytes_never_panics_for_any_length_byte.patch
```

The others follow the same pattern with its own name. The failing run prints
`VERIFICATION:- FAILED` and `cargo kani` exits 1.

## Using it

The project has not published this crate, and publishing is on hold. No release tag exists yet.
Depend on it by git, pinned to a commit of this repository's `main` and never to a branch:

```toml
[dependencies]
environment_contract = { git = "https://github.com/partsfoundry/environment_contract", rev = "<full commit hash>" }
```

Once a pre-release tag exists, use `tag = "<that tag>"` in place of `rev`.

## Fuzzing

Weekly fuzzing is off for this crate, because the reader has `unsafe` code in one place:
`ConfigurationPage::view` reads through a raw pointer.

## BUGS

- The lists are short on purpose. `KNOWN_LOCALES` spells the codeset `UTF-8`, as glibc's `LANG`
  does, while `locale -a` prints `utf8`. Nobody has verified whether `setlocale` treats the two alike.

## Minimum Rust version

Rust 1.88. To check it, install the toolchain and run the tests with `+1.88`:

```sh
rustup toolchain install 1.88 --profile minimal
cargo +1.88 test
```

## License

Licensed under either of MIT (LICENSE-MIT) or Apache-2.0 (LICENSE-APACHE), at your option.
