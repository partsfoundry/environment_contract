# Changelog

Dates are UTC. One line per release, what changed and why, so a reader of the diff has the
sentence beside it.

## Unreleased

- First version.
- `VERSION` is the pair 1.0 (`1 << 16`): the breaking part in the high half, the additions part
  held at zero. Before, it read as 0.1. Its documentation lists the numbers it covers, the three
  lists of accepted values among them.
- The refusal type is `Error`, and `#[non_exhaustive]`, so a later variant breaks no caller.
- `ConfigurationView` prints its three answers in `Debug`, not the page's 107 bytes.
- `Error`, `PageBuilder` and `ConfigurationView` derive `Hash`, and `ConfigurationPage` derives
  `PartialEq`, `Eq` and `Hash`.
- The setters and `build` are `const fn`, so a fixed page builds in a `const`. `build_into` writes
  the page into a frame the caller holds.
- The seven field offsets are public.
- The setters list their refusal under an Errors heading, the examples use `?`, and the README's
  example runs as a doctest.
- The crate page defines inert configuration, shows the layout and has an example.
- The manifest lists the files a package carries.
- `PageBuilder` has no lifetime. A setter still takes any `&str`, and keeps the list's own
  `&'static str` member, so a builder outlives the string its caller passed.
- `ConfigurationView::read` replaces `ConfigurationView::new`. It checks the magic once and
  refuses a page without it with a `ReadError`: `ForeignMagic` for another start, a zeroed frame
  included, and `OtherVersion` for a magic that differs only in its version digit. Before, every
  accessor answered `None` for such a page, so start-up code could not tell a missing page from
  a missing key.
- `ConfigurationView` implements `TryFrom<&[u8]>`, which reads the first 107 bytes of a slice such
  as a whole frame, and refuses a shorter slice with `ReadError::TooShort`.
- `ConfigurationPage::new` takes a `*const [u8; PAGE_CONTENT_BYTES]` in place of a `u64`, which a
  32-bit target would cut short. Its `view` is public and returns what `ConfigurationView::read`
  returns, and its three forwarding accessors are gone: a reader writes
  `page.view()?.time_zone()`.

## BUGS

- The template's lag check guards the CI pin, not this file; a change that matters to a user of
  the crate belongs in a release line here.
