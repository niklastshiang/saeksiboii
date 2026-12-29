# Changelog

Releases are numbered <major>.<minor>: a major release is one with a catcher
worth announcing, a minor one is everything between two of them, and the count
goes on and never starts again. The number promises nothing about compatibility (not
SemVer). The tag is v<major>.<minor>.0 and the name "Release <major>.<minor>";
the third number is there because Hugo modules only accept versions with three
numbers. Read the notes of a release before you update: they say when a site
has to change its configuration or content.

Release notes (owner, 2026-12-10): each release has a catcher, the one thing
it is about, said so that it tells and, where it fits, amuses. Its title on
GitHub is `Release <major>.<minor>: <catcher>` (for example, before
minor releases, "Release 4: project colours"), the first paragraph of its
notes says the catcher in one or two sentences, and the README shows the latest
release's catcher near its top, linked to the release. Before a release, Claude proposes the catcher and the
first paragraph to the owner and settles both with him; the rest of the notes
Claude writes on its own. Taaada announces only the title and the first
paragraph in the owner's Telegram channel, and only for tags beginning with
`v` (`.github/workflows/announce.yml`).

The theme has no `go.mod` on purpose. Go wants the major version in the path of
a module that has one (`.../saeksiboii/v6`), so with a `go.mod` every release
would need a new path here, in every site and in the list of themes.gohugo.io.
Without one, `github.com/niklastshiang/saeksiboii` works for every release
(tried on 2026-12-15 with Hugo 0.170.1 and Go 1.27.5).

## Release 7 (v7.0.0, 2026-12-28)

Your work first. The start page leads with your projects and books, and you
can step back: the photo and the blog are now optional.

- The start page groups the featured projects by kind (Apps, Books, ...), one
  wide card each. The kinds are also the navigation, before the menu `main`.
  The project list and "More projects" use the same wide cards.
- `params.banner = false` leaves out the photo with your name. Default: on.
- The blog can be hidden with one block in the site's `hugo.toml` (README,
  "Banner and blog"); nothing links to it then. Default: on.
- Books: a cover on the card and a page of their own with a sample, readers'
  voices, shops and facts (`book:`).
- `story:` ties a project to the post about it: a link while the blog is on,
  the text itself while it is hidden.
- `about:` in the front matter of the start page: a line in the footer.
- Site colours with a light `on_accent` no longer make the "New!" badge and
  the button of the highlighted card light on light.
- **When you update:** the anchors on the start page are now the kinds (`#app`)
  instead of `#projects`; the text key `hero_projects` is gone; your name in the header
  is smaller and muted. Move a link to a project's post from `links:` to
  `story:` if you want to hide the blog.

## Release 6 (v6.0.0, 2026-12-15)

Your projects get a shop window. Give a project a `landing:` block, and its
page becomes a product page: a big opening, steps with pictures, numbers and
downloads, still without a line of JavaScript.

- Landing parts for project pages, all optional: an opening with a badge, a
  headline, buttons and either one picture or three phones; feature cards;
  numbered steps; big numbers; what it needs; a centred statement; download
  rows. They use the project's own `colors:`. A typing error or a missing
  picture stops the build with a message that names the file and the key. See
  the README, "Landing parts"; the demo's Pocket Synth shows them.
- `card_image` (and `card_image_dark`): a picture for the project card that is
  shown whole instead of cropped to 10:7.
- Links of a project: `ref:` points to a page of the site and fails the build
  when it is missing; `page: false` leaves a link off the project page.
- Project card pictures load a smaller step on phones and tablets (the `sizes`
  match the card's real width), so the start page weighs about 40 KB less on a
  phone; they stay sharp up to a pixel ratio of 3.
- `params.home_title`: a longer title for the start page, in the browser tab
  and in search results. Without it the title is the site's `title`.
- The README shows how to use the theme as a Hugo module, and there is a form
  for questions, ideas and thanks.
- **When you update:** a card now shows only the links marked `card: true` as
  soon as its project has one; until now only the highlighted card did. A
  project without `landing:` keeps its page as it was.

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
