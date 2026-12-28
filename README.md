<h1 align="center">
  <code>SÄKSIBOII://THEME</code>
</h1>

<p align="center">
  <strong>A loud Hugo theme for a personal site.</strong><br/>
  <em>Your projects and books as big cards; a full-bleed photo with your name and a small blog if you want them. No JavaScript, no cookies, no tracking.</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/niklastshiang/saeksiboii/main/docs/badges/facts-hugo.svg" alt="Hugo 0.165.0 or newer" />
  <img src="https://raw.githubusercontent.com/niklastshiang/saeksiboii/main/docs/badges/facts-javascript.svg" alt="JavaScript: none" />
  <img src="https://raw.githubusercontent.com/niklastshiang/saeksiboii/main/docs/badges/facts-cookies.svg" alt="cookies: none" />
  <img src="https://raw.githubusercontent.com/niklastshiang/saeksiboii/main/docs/badges/facts-accessibility.svg" alt="axe: WCAG 2 AA" />
  <a href="LICENSE"><img src="https://raw.githubusercontent.com/niklastshiang/saeksiboii/main/docs/badges/facts-license.svg" alt="license: GPL-3.0-or-later" /></a>
</p>

<p align="center">
  <strong>Latest:</strong> <a href="https://github.com/niklastshiang/saeksiboii/releases/tag/v6.0.0">Release 6: Your projects get a shop window</a>
</p>

<p align="center"><sub>Badges: <a href="scripts/badges">scripts/badges</a>, rendered with <a href="https://shieldcn.dev">shieldcn</a>.</sub></p>

<p align="center">
  <a href="https://saeksiboii.tshia.ng/"><strong>Demo</strong></a> ·
  <a href="#-what-it-can-do">What it can do</a> ·
  <a href="#-install">Install</a> ·
  <a href="#-configure">Configure</a> ·
  <a href="#-content">Content</a> ·
  <a href="#-develop">Develop</a> ·
  <a href="#-license">License</a>
</p>

![The demo's start page: a man in a suit and sunglasses in front of a dark red wall, the name Mister Säksiboii on the right; beside it the projects on a phone](https://raw.githubusercontent.com/niklastshiang/saeksiboii/main/images/screenshot.png)

The design of [tshia.ng](https://tshia.ng), the site of Niklas Tshiang Tshiananga, as a theme
anyone can use. It was built there and still runs there; the history before the move is in the
[tshia.ng repository](https://github.com/niklastshiang/tshia.ng).

---

## `> WHAT IT CAN DO`

### A first screen that is all you, if you like

- **It is an option.** `params.banner = false` leaves the photo out, and your projects open the
  page.
- **Your photo, edge to edge,** with your name set huge over it, one word per line, and jump
  links to each kind of project, your blog and a "Now" page.
- **Phones get their own crop.** You pick the middle of the portrait cut-out
  (`hero_focus`), and whether the text sits at the top or the bottom of it.
- **Text where the photo is dark.** Name and links go right-bottom, right-top or left-bottom.
  The check script measures the contrast of every word on the actual photo, on desktops and
  on phones.
- **No photo?** Then your name stands big on the accent colour.

### Projects that show off

- **Grouped by kind** on the start page: apps, books, whatever you make. The same groups are the
  navigation.
- **Books look like books:** a cover on the card, and a page with a sample, readers' voices with
  stars, and the shops.
- **Big cards** with a kind (app, book, website, or one you make up), a status (in progress,
  published, discontinued) and a year.
- **One project in your accent colour,** first in the list, with a "New!" sticker.
- **A gallery that scrolls sideways** and snaps to each picture, without a line of JavaScript.
  Screenshots can come in a light and a dark version; the browser shows the one that fits.
- **Buttons on the card** for the links that matter (download, buy, source), the rest on the
  project's page.

### A small blog

- **Hide it and bring it back** with one block in `hugo.toml`. The posts stay in your repository.
- **Tags, reading time, a teaser** from the start of the text or your own description, and a
  thumbnail if you want one. Every tag has its own page, and `/tags/` lists them all.
- **RSS, and Atom too** if you like. Opened in a browser, the feeds do not show raw XML:
  they explain what a feed is and how to subscribe, styled with CSS, no XSLT.

### No JavaScript, still fun

- **Kaomojis** at the end of posts, in empty lists and on the 404 page. (ﾉ◕ヮ◕)ﾉ*:･ﾟ✧
- **A visitor counter like it's 1999,** as digits in a little display. It counts nothing: you set the
  number.
- **A "this site runs without JavaScript" badge** in the footer.
- **`curl` your site.** The start page also exists as plain text with ANSI colours in your
  accent colour, made for the terminal. A three-line server rule hands it to `curl`.
- **Printing works.** Light pages whatever the screen shows, without navigation or buttons,
  and a small note at the end.
- **Arrows after links** that lead to other sites.

Every extra can be switched off.

### Fast, private, accessible

- **No JavaScript, no cookies, no requests to anyone else.** Fonts (Unbounded, Figtree,
  Space Mono) are part of the theme. A strict Content Security Policy without scripts fits it.
- **Small:** the demo's start page is about 105 KB without the photo.
- **Images** in several widths as WebP, with `srcset`, width and height, so nothing jumps
  while loading.
- **Light and dark** follow the system setting; dark when there is none.
- **Checked with axe against WCAG 2 AA** in light and dark, with valid HTML and CSS and no
  broken links. Every push runs these checks.

### Yours

- **Your accent colour** in three lines of config; the terminal version follows it.
- **Your own CSS** in `assets/css/custom.css`, added at the end, with every design token as a
  custom property.
- **One language or several,** with a language switch and `hreflang`. Interface texts in
  English and German; add your own language with one file.
- **Found and verified:** JSON-LD for your person with your profiles, link previews with your
  picture, and `rel="me"` on your profile links so Mastodon shows your site as verified.

---

## `> INSTALL`

Hugo **0.165.0 or newer**, standard edition (the extended edition works too, but is not needed).
Older versions reserve `kind` in front matter.

Add the theme as a Git submodule and name it in your `hugo.toml`:

```console
git submodule add https://github.com/niklastshiang/saeksiboii.git themes/saeksiboii
```

```toml
theme = "saeksiboii"
```

**Or as a Hugo module,** without a submodule. This needs [Go](https://go.dev/dl/) on every machine
that builds the site. Leave out the line `theme = "saeksiboii"` and write instead:

```toml
[module]
  [[module.imports]]
    path = "github.com/niklastshiang/saeksiboii"
```

```console
hugo mod init example.org/my-site
hugo mod get github.com/niklastshiang/saeksiboii@v5.0.0
```

Go notes the version as `v5.0.0+incompatible` in your `go.mod`. That only means that the theme has
no `go.mod` of its own; it works all the same.

To try the demo locally (from a submodule or a clone):

```console
cd themes/saeksiboii/exampleSite
hugo server --themesDir ../..
```

---

## `> CONFIGURE`

Hugo takes some settings only from the site, not from a theme. Copy these into your
`hugo.toml` (the demo's [`exampleSite/hugo.toml`](exampleSite/hugo.toml) is a complete
example):

```toml
baseURL = "https://example.org/"
title = "Mister Säksiboii"  # shown big on the start page, one word per line
theme = "saeksiboii"

enableRobotsTXT = true

# Optional: every tag has its own page, and /tags/ lists them all.
# To leave that overview out:
# disableKinds = ["taxonomy"]

[outputs]
  home = ["html", "rss"]    # add "terminal" for the curl version
  term = ["html"]

# Optional: an Atom feed beside RSS for the blog.
[[cascade]]
  outputs = ["html", "rss", "atom"]
  [cascade.target]
    kind = "section"
    path = "/blog"

[params]
  author = "Mister Säksiboii"
  description = "One sentence about you, for search engines and link previews."
  home_title = "Mister Säksiboii: apps and books"  # optional: the start page's title in the tab and in search results
  # banner = false          # optional: no photo with your name on the start page, see "Banner and blog"
  now = "/now"              # a page linked as "Now" from the start page; leave out for none

  # Profiles in the footer and in the JSON-LD (sameAs), in this order.
  # icon: one of signal, telegram, github, mastodon, bluesky (data/icons.yaml).
  [[params.profiles]]
    name = "Mastodon"
    icon = "mastodon"
    url = "https://mastodon.example/@saeksiboii"
```

### Sections

The theme finds your projects and your blog by their Hugo **type**: `projects` and `blog`. A
section in `content/projects/` or `content/blog/` has that type on its own. If you name it
differently, give it the type with a cascade, for example for `content/work/`:

```toml
[[cascade]]
  type = "projects"
  [cascade.target]
    path = "{/work,/work/**}"
```

The header shows the kinds of your projects on the start page, then the menu `main`. The projects
section itself is left out there, its kinds are already in the header. Pages in the menus `main` and `footer` (small links at the bottom) are set in their
front matter:

```yaml
menus:
  main:
    weight: 10
```

### Banner and blog

Both are on unless you switch them off, and both come back by undoing it.

**No banner:** the start page opens with your projects. Neither the photo nor the text of
`content/_index.md` is shown, and the photo is not used for link previews; the first project with
an `image` takes its place.

```toml
[params]
  banner = false
```

**Hide the blog:** Hugo then builds none of its pages, and the theme drops every link to it. The
posts stay in `content/blog/`. Delete the block to bring the blog back.

```toml
[[cascade]]
  [cascade.build]
    render = "never"
    list = "never"
    publishResources = false
  [cascade.target]
    path = "{/blog,/blog/**}"
```

If a project tells its story in a post, name the post with `story: "/blog/<name>"` in the project's
front matter instead of linking it in `links:` or in the text. The project page links to the post, and carries its
text itself while the blog is hidden.

### Colours

```toml
[params.colors]
  accent = "#2f6fdf"        # the accent surface, buttons, accent text on dark
  on_accent = "#ffffff"     # text on the accent surface
  accent_light = "#1d4a9e"  # accent text on light backgrounds and in print
  accent_dark = "#8ab4f8"   # accent text on dark backgrounds
```

All four are optional. Without `accent_light`, the theme mixes it from `accent` and black.
Without `accent_dark`, accent text on dark backgrounds is `accent` itself, as before. Set it when
your accent surface is too dark to be text on a dark page. The key sets `--accent-dark`; the
link-preview images are filled with `accent`, which must then be a hex value.
Check the contrast of your own colours; the default orange is checked, and so is the demo's
lilac (`accent = "#cf7bd8"`, `accent_light = "#83339e"`).

#### Colours per project

A project can have colours of its own. Its page, the whole page including navigation and footer,
and its card on the start page and in the project list then use them; every other page keeps the
site's colours. Put the same four keys under `colors:` in the project's front matter:

```yaml
colors:
  accent: "#183a63"        # a night blue surface ...
  on_accent: "#ffffff"     # ... with white text on it
  accent_light: "#1a5fb4"  # blue text on light backgrounds
  accent_dark: "#99c1f1"   # and a lighter blue on dark ones
```

A key you leave out comes from the site's `params.colors`, then from the theme's defaults. Two
follow the project's own `accent` when it sets one: `accent_light` is mixed from it, `accent_dark`
is it. A project that sets only `accent` therefore does not get the site's accent text next to its
own surface. Set `on_accent` as well if the surface is dark or very light.

The rules are written into the theme's one stylesheet at build time, as one small class per set of
colours (`pc-` and a hash of the values) on the page's `<html>` and on the card. No `style`
attribute and no `<style>` element, so a Content-Security-Policy with `style-src 'self'` stays as
strict as it is. A site with no `colors:` in any project gets exactly the CSS and HTML it got before.
Colours go in each language file of the project; Hugo has no shared front matter for the files of
one page. The card of a highlighted project shows its deep shade of the accent for the "New!" badge
and the primary button, not `on_accent`, so light text on a dark surface stays readable. Link
previews of the project's page are filled with its `accent`. Check the contrast of the colours
you pick, as for the site's.

For anything else, put CSS into `assets/css/custom.css` in your site. The theme adds it at the
end of its stylesheet, so it can change the custom properties in
[`assets/css/tokens.css`](assets/css/tokens.css) and any rule.

### Extras

| Extra | How to switch it | Default |
|---|---|---|
| Kaomojis at the end of posts, in empty lists, on the 404 page | `params.extras.kaomoji = false` | on |
| "This site runs without JavaScript" badge, linking to disable-javascript.org | `params.extras.nojs_badge = false` | on |
| A note at the end of printed pages | `params.extras.print_note = false` | on |
| An arrow after links to other sites | `params.extras.external_arrow = false` | on |
| A made-up visitor counter in the footer (nothing is counted) | `params.counter = 1337`, the number to show | off |
| Atom feed for the blog | the cascade above | off |
| Text version of the start page for `curl` | `"terminal"` in `[outputs] home`, plus a server rule | off |

The text version is `/terminal.txt` (and `/<lang>/terminal.txt`), plain text with ANSI colours.
Hugo only builds it; your web server has to hand it to `curl`. With Caddy:

```caddyfile
@curl {
	path /
	header User-Agent curl/*
	file /terminal.txt
}
header @curl Content-Type "text/plain; charset=utf-8"
header / Vary User-Agent
rewrite @curl /terminal.txt
```

### Texts

The interface texts are in [`i18n/en.yaml`](i18n/en.yaml) and [`i18n/de.yaml`](i18n/de.yaml).
To change one, or to add a language, put a file with the same keys into your site's `i18n/`.
Project kinds are keys `kind_<name>` with `one` and `other`; a new kind needs only that.

---

## `> CONTENT`

### Start page (`content/_index.md`)

```yaml
---
title: "Hello!"
about: "One line about you, in the footer of every page."  # optional, Markdown allowed
hero: hero.jpg            # a photo next to this file, landscape, 2400 px wide or more
hero_alt: "What the photo shows"
hero_text: right-bottom   # where name and links sit on wide screens: right-bottom, right-top, left-bottom
hero_focus: 0.5           # phones: the middle of the portrait crop, 0 (left) to 1 (right)
hero_text_phone: bottom   # phones: bottom or top, for photos that are light at the bottom
build:
  publishResources: false # only the resized photos go to public/
---

A few sentences about you, shown below the photo (not without the banner).
```

### Projects (`content/projects/<name>/index.md`)

```yaml
---
title: "Pocket Synth"
summary: "One sentence, on the card and as the lead of the page."
kind: app                 # app, book, website, or your own (see Texts)
status: published         # in-progress, published, discontinued
year: 2026
cover: icon.svg           # small next to the title, or large on cards without a gallery
image: shot-1.png         # for link previews
weight: 10                # order; the highlighted project comes first
featured: true            # show on the start page
highlight: true           # the card in the accent colour; at most one project
colors:                   # optional: own colours for the page and the card, see Colours
  accent: "#2a9d8f"
links:
  - label: "Download"
    url: "https://example.org/download"
    card: true            # also a button on the card
    page: false           # optional: not in the link list below the text (a landing
                          # page offers it in its own parts); the card keeps it
  - label: "How it came about"
    ref: "/blog/how-it-came-about"   # instead of url: a page of the site (Hugo's relref,
                                     # the build fails if it is missing); no outside arrow
gallery:                  # a scrolling gallery, no JavaScript
  - src: shot-1.png
    dark: shot-1-dark.png # optional, shown in dark mode
    alt: "What the picture shows"
card_image: banner.png    # optional: the card's picture, shown whole with rounded corners
card_image_dark: banner-dark.png  # instead of cropped to 10:7; the dark variant is optional
credit: "Optional line below the gallery, Markdown allowed."
story: "/blog/how-it-came-about"  # optional: the post about it, see "Banner and blog"
---
```

Run `hugo new projects/<name>/index.md` to start from the archetype.

#### Books (`kind: book`)

A book's card and page stand on the accent colour with the cover (`cover:`, a portrait picture;
without one the title is set as a cover). The page shows, in this order: cover, title and buttons;
the sample; the Markdown text as the blurb; the voices; the shops; the facts. Every key is optional.

```yaml
book:
  sample: |                 # Markdown
    The first page of the book.
  voices:                   # what readers say
    - text: "It stops exactly where it gets interesting."
      stars: 1              # optional, 1 to 5
      name: "K."            # optional
      source: "Where it was said"   # optional
      url: "https://..."    # optional, links the source
  voices_note: "How you pick the voices and whether you check them."
  shops:                    # the first is the big button, the others are links
    - {name: "Example Books", url: "https://..."}
  price: "Paperback, 12 €"
  isbn: "978-..."
  facts:
    - {label: "Pages", value: "160"}
```

Only quote real readers. In the EU, a shop or an author who shows reviews has to say whether and how
they are checked: that is what `voices_note` is for. An unknown key, an entry without its
required keys, or a number of stars other than 1 to 5 stops the build.

#### Landing parts (`landing:`)

A project can turn its page into a product page. Add an optional `landing:` map to its front
matter; every key in it is optional, and a project without it renders as before. The page then
shows, in this order: the hero, features, steps, results, needs, the gallery, the statement and
the download rows, in full-width bands that take turns between the page's colour and a tint; then
the Markdown text, the project's `links`, and the other projects. The colours of `colors:` apply
by themselves. The words come from the front matter, so each language file has its own.

```yaml
landing:
  badge: "Android · Free"           # a pill above the headline
  headline: "Lyrics synced. Tags done."   # the page's h1; the title stays visible beside the icon
  lead: "One or two sentences."
  buttons:                          # the first is filled, the others outlined
    - label: "Get it"
      url: "#get"                   # an anchor, or any URL
  facts:                            # short cards under the buttons
    - title: "On your phone"
      text: "No account"
  hero:                             # either one picture ...
    image: showcase.png
    dark: showcase-dark.png         # optional, shown in dark mode
    alt: "What the picture shows"
    trim: true                      # optional: crop to the middle 62 % in height (a staged picture
                                    # with a wide transparent margin above and below)
    # ... or three phone screenshots in CSS-drawn frames (left, middle, right):
    # phones:
    #   - {src: a.png, alt: "..."}
    #   - {src: b.png, alt: "..."}   # in front and larger
    #   - {src: c.png, alt: "..."}
  features:                         # cards; id "features"
    title: "What it does"
    intro: "Optional."
    items:
      - title: "Lyrics"
        text: "..."
        details:                    # optional label and value lines inside the card
          - {label: "Time", value: "about 15 seconds"}
  steps:                            # numbered, text beside its picture; id "how"
    title: "How it works"
    intro: "Optional."
    items:
      - title: "Open a song"
        text: "..."
        image: step-1.png           # optional; with alt (required then) and dark
        alt: "..."
  results:                          # big numbers; id "results"
    title: "How well does it work?"
    items:
      - {value: "78 %", label: "Optional", text: "of the lines were right."}
  needs:                            # label and value rows; id "needs"
    title: "What it needs"
    items:
      - {label: "Phone", value: "Android 16 or newer"}
  statement:                        # centred; id "privacy"
    title: "Your songs never leave your phone."
    text: "..."
    link: {label: "The privacy statement", url: "https://..."}   # optional
  get:                              # download rows, the first filled with the accent; id "get"
    title: "Get the app"
    intro: "Optional."
    items:
      - {title: "GitHub", text: "Optional.", label: "Download", url: "https://..."}
```

`features`, `steps`, `results`, `needs` and `get` need a `title` and `items`; `intro` is
optional everywhere. The gallery (`gallery:`) takes its place before the statement; do not
repeat its first picture in the hero. A step picture that is taller than wide gets a phone frame,
a wider one a plain edge. Pictures come from the project's bundle and need an `alt`. A key the
theme does not know, a missing required key, a picture that is not in the bundle, or a number of
phones other than three stops the build with a message naming the file and the key. The CSS is
`assets/css/landing.css`; it is only part of the stylesheet of a page that has `landing:`.
The demo's Pocket Synth shows a small one.

### Blog posts (`content/blog/<name>/index.md`)

```yaml
---
title: "Why I build small apps"
date: 2026-11-20
tags: ["apps", "craft"]
description: "Optional; otherwise the start of the text is the teaser."
image: picture.jpg        # optional thumbnail in the list, and for link previews
---
```

### Other pages

Every other page uses a simple text layout. `image:` in any page's front matter sets its link
preview picture; `params.image` (a file in your `assets/`) is the fallback, then the start
photo.

Images in the text go through the shortcode `figure`, so they get the same treatment as all
other pictures:

```markdown
{{</* figure src="picture.jpg" alt="What it shows" caption="Optional" */>}}
```

---

## `> DEVELOP`

Nothing needs to be installed except `bash`, `git`, `python3` and, for the full check,
`podman`.

```console
git clone https://github.com/niklastshiang/saeksiboii.git
cd saeksiboii/
scripts/hugo server --source exampleSite   # demo at http://localhost:1313/
scripts/check                              # everything below, from scratch
```

- **`scripts/hugo`** runs the pinned Hugo version and downloads it into `.bin/` on first use;
  `HUGO_MIN=1 scripts/hugo` runs the oldest supported one. The download is verified against
  checksums stored in the script.
- **`scripts/check`** builds the demo and runs nine checks; it exits on the first failure and
  must be green before every commit. CI runs the same script.

| Step | What it checks |
|---|---|
| 1 | The demo builds with Hugo 0.165.0 and with the pinned version, without warnings |
| 2 | No JavaScript, no external resources, nothing inline |
| 3 | Two variants: one language; every extra, the banner and the blog off, with own colours |
| 4 | Links, below the subpath `/saeksiboii/` (htmltest) |
| 5 | Valid HTML and CSS (Nu Html Checker) |
| 6 | Accessibility in light and dark (pa11y with axe) |
| 7 | Contrast of the text on the photo, on desktops and phones |
| 8 | Size budget of the start page |
| 9 | Workflows: actions pinned to commits, permissions set |

Steps 4 to 8 run in containers pinned by digest, with no network, so podman is the only
requirement.

- **`scripts/shots`** builds `images/screenshot.png` and `images/tn.png` for
  [themes.gohugo.io](https://themes.gohugo.io) from the demo. It needs ImageMagick 7.
- **`scripts/badges`** renders the badges above into `docs/badges/`.

The workflow [`.github/workflows/theme.yml`](.github/workflows/theme.yml) runs `scripts/check`
on every push and pull request; on `main` it then uploads the demo to its web server.
Dependabot keeps the actions and pa11y current. Changes are listed in
[`CHANGELOG.md`](CHANGELOG.md).

Questions, ideas and thanks are welcome as an
[issue](https://github.com/niklastshiang/saeksiboii/issues/new/choose), in English or German.

---

## `> ORIGIN`

The code of this theme comes from an AI: Claude (Anthropic) wrote, tested and documented it in
Claude Code, first for tshia.ng, then as this theme. Niklas sets the goals, makes every
decision and approves the result. The demo's texts were written by Claude as well.

---

## `> LICENSE`

The theme is free software under the **GNU General Public License, version 3 or later**
([`LICENSE`](LICENSE)). A site that uses it does not become GPL: your texts and pictures are
yours. If you change the theme and pass the changed version on, it stays under the GPL.
Copyright © 2026 Niklas Tshiang Tshiananga.

Not covered, each under its own terms:

- **Fonts** in `static/fonts/`: Unbounded, Figtree and Space Mono, SIL Open Font License 1.1
  (texts next to the files).
- **Icons** in `data/icons.yaml`: [Simple Icons](https://simpleicons.org), CC0.
- **Demo photos**: `exampleSite/content/hero.jpg` is "Elegant man near a red wall" by Ayo
  Ogunseinde, [CC0](https://creativecommons.org/publicdomain/zero/1.0/), via
  [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Elegant_man_near_a_red_wall_(Unsplash).jpg);
  `exampleSite/content/blog/small-apps/tunnel.jpg` is cut from "Into the Light" by Chris B,
  CC0, via
  [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Into_the_Light_(Unsplash).jpg).
  Everything else in the demo was made for it and is under the GPL.

---

<p align="center">
  <a href="https://saeksiboii.tshia.ng/">Demo</a> ·
  <a href="https://tshia.ng">tshia.ng</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>
