# Changelog

Every release counts one up: v1.0.0, v2.0.0, v3.0.0 and so on, named
"Release 1", "Release 2", … The tags keep the form vX.0.0 because Hugo
modules only accept versions with three numbers. Read the notes of a
release before you update: they say when a site has to change its
configuration or content.

Release notes (owner, 2026-12-10): each release has a catcher, the one thing
it is about, said so that it tells and, where it fits, amuses. Its title on
GitHub is `Release <n>: <catcher>` (for example "Release 4: project
colours"), the first paragraph of its notes says the catcher in one or two
sentences, and the README shows the latest release's catcher near its top,
linked to the release. Before a release, Claude proposes the catcher and the
first paragraph to the owner and settles both with him; the rest of the notes
Claude writes on its own. Taaada announces only the title and the first
paragraph in the owner's Telegram channel, and only for tags beginning with
`v` (`.github/workflows/announce.yml`).

The theme has no `go.mod` on purpose. Go wants the major version in the path of
a module that has one (`.../saeksiboii/v6`), so with a `go.mod` every release
would need a new path here, in every site and in the list of themes.gohugo.io.
Without one, `github.com/niklastshiang/saeksiboii` works for every release
(tried on 2026-12-15 with Hugo 0.170.1 and Go 1.27.5).

## Not released yet

- New key `params.home_title`: a longer title for the start page, in the
  browser tab and in search results. Without it the title is the site's
  `title`, as before; the name on the photo is always `title`. The demo uses
  it to say that it is a Hugo theme, and its start page links to the
  installation and to tshia.ng, a real site with the theme.
- The README shows how to use the theme as a Hugo module.
- Issues have a form for questions, ideas and thanks.

## Unreleased

- Landing parts for project pages: an optional `landing:` map in a project's
  front matter turns its page into a product page, like stickler.tshia.ng:
  hero (badge, headline, lead, buttons, facts, a picture or three phones),
  feature cards, numbered steps with pictures, big numbers, a list of needs,
  the gallery, a centred statement and download rows, in full-width bands.
  Built from partials (`layouts/_partials/landing/`) and one stylesheet,
  `assets/css/landing.css`, that only a page with `landing:` loads. A project
  without it renders byte for byte as before. The gallery code moved into the
  partial `project-gallery.html` (same output). Unknown or missing keys stop the
  build with a message that names the file and the key. See the README, "Landing
  parts". The demo's Pocket Synth shows it. The hero is left-aligned (with
  `phones` the text left and the phones right from 60rem), nothing casts a
  shadow. A link with `page: false` stays off the link list below the text of a
  project page (the card still uses it with `card: true`). A link can have `ref:`
  (a page of the site, resolved with Hugo's `relref`, so a missing page fails the build)
  instead of `url:`. `card_image` (and `card_image_dark`) gives the project card a
  picture that is shown whole, with rounded corners, instead of the 10:7 crop. A
  card shows only the links marked `card: true` when its project has any (it
  already did for the highlighted card); a link's `ref:` works on the card too; a
  landing hero with `trim` is cropped the same way on the card.

## Release 5 (v5.0.0, 2026-12-10)

This was a short trial: it's flat again. The neumorphism details of Release 3
are gone, the theme looks as it did in Release 2; the visitor counter stays
text.

- The neumorphism details of Release 3 are gone: the theme is flat again, as
  in Release 2. No soft shadows on buttons, tags, the navigation, the footer
  icons, the gallery, quotes, inline code, pictures or the empty state; the
  footer line and `hr` are plain lines again.
- The visitor counter stays text, now in a flat display on the card colour.
- Gone again: the tokens `--nm-bg-dark`, `--nm-bg-light`, `--nm-card-dark`,
  `--nm-card-light`, the wrapper elements `card__well`, `card__chip`,
  `project__well`, `post-item__frame`, `figure__frame`, `carousel-tray` and
  `chip`. A site that styles them itself can drop those rules.
- Stays: the `bluesky` mark, the padded code blocks, colours per project and
  the `.visually-hidden` class.
- Nothing to configure.

## Release 4 (v4.0.0, 2026-12-10)

- Projects can have their own colours. `colors:` in a project's front matter
  takes the same keys as `params.colors` (`accent`, `on_accent`,
  `accent_light`, `accent_dark`). The project's whole page, including
  navigation and footer, and its card on the start page and the project list
  use them; the rest of the site keeps the site's colours. A missing key comes
  from the site; `accent_light` and `accent_dark` follow the project's own
  `accent` when it sets one. The rules go into the theme's one stylesheet as
  a class per set of colours, so a policy with `style-src 'self'` is enough.
  The link-preview image of the project's page is filled with its `accent`.
  The demo's Field Notes uses it (teal).
- New key `params.colors.accent_dark`: accent text on dark backgrounds, for an
  accent surface that is too dark to be text on a dark page. Without it
  `accent` is used, as before.
- New partials `project-colors.html` and `project-colors-css.html`; `head.html`,
  `baseof.html`, `project-card.html` and `projects/page.html` call them.
- Nothing changes for a site that sets none of it: the HTML and the CSS are
  byte for byte those of Release 3 (checked by building tshia.ng with both and
  comparing `public/`).

## Release 3 (v3.0.0, 2026-12-10)

- Small neumorphism details: soft double shadows make things look raised or
  pressed in. Structure, colours, fonts and radii stay. Raised: secondary
  buttons (pressed in under the pointer), the lit primary buttons, the small
  icon on a project card, footer profile icons, the language switch, pictures
  from the `figure` shortcode. Pressed in: covers (in wells) and blog
  thumbnails in frames, tags, the current page in the navigation,
  blog rows under the pointer, the gallery tray and its dots, quotes and
  inline code, the empty state, the counter. The footer line and `hr` are an
  engraved groove. On the home page the header stays plain text on the photo.
  Body text, cards and the orange card stay flat; there are no shadows in
  print and a border instead in forced-colours mode.
- New design tokens `--nm-bg-dark`, `--nm-bg-light`, `--nm-card-dark`,
  `--nm-card-light` (the shadow colours per scheme). The orange card's pair
  and the primary buttons' lit and shaded edges are mixed from `--orange`
  with `color-mix()`, so `params.colors` keeps working.
- The visitor counter is text now, not a pixel image: the number, six digits,
  in a pressed-in display. `assets/counter.svg` is gone. Screen readers still
  get the `counter_alt` text.
- New markup: wrapper elements around project, post and figure images
  (`card__well`, `card__chip`, `project__well`,
  `post-item__frame`, `figure__frame`, `carousel-tray` around the gallery) and around the footer icons (`chip`),
  and a `.visually-hidden` class. A site that overrides these templates or
  styles these elements itself may need to adjust.
- Fenced code blocks (`pre`) in text get padding, rounded corners and sideways scrolling for long lines; the highlighter's background stays and there is no shadow.
- A `bluesky` mark in `data/icons.yaml` (Simple Icons, CC0).
- Nothing to configure for a site that uses the theme's templates and CSS.

## Release 2 (v2.0.0, 2026-12-01)

- An overview of all tags at `/tags/`, A to Z, and an "All tags" link on
  every tag page. Before, a site without `disableKinds = ["taxonomy"]` got
  a warning about a missing layout.
- Nothing to change: a site that sets `disableKinds = ["taxonomy"]` keeps
  working as before, without the overview and without the link.

## Release 1 (v1.0.0, 2026-12-01)

First release, taken out of [tshia.ng](https://github.com/niklastshiang/tshia.ng),
where the design was built.
