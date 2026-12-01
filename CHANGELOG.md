# Changelog

Every release counts one up: v1.0.0, v2.0.0, v3.0.0 and so on, named
"Release 1", "Release 2", … The tags keep the form vX.0.0 because Hugo
modules only accept versions with three numbers. Read the notes of a
release before you update: they say when a site has to change its
configuration or content.

## Release 2 (v2.0.0, 2026-12-01)

- An overview of all tags at `/tags/`, A to Z, and an "All tags" link on
  every tag page. Before, a site without `disableKinds = ["taxonomy"]` got
  a warning about a missing layout.
- Nothing to change: a site that sets `disableKinds = ["taxonomy"]` keeps
  working as before, without the overview and without the link.

## Release 1 (v1.0.0, 2026-12-01)

First release, taken out of [tshia.ng](https://github.com/niklastshiang/tshia.ng),
where the design was built.
