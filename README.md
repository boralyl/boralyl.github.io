# aarongodfrey.dev

A **Jekyll** a static site generator for my personal blog.

## Fresh Install

Install the Ruby version in `.ruby-version` (rbenv, chruby and mise pick it up
automatically), then install the gems.

```bash
$ bundle install
```

## Running Locally

```bash
$ bundle exec jekyll serve --incremental --drafts --watch --future
```

## Deploying

Pushing to `main` runs `.github/workflows/jekyll.yml`, which builds the site with the
`Gemfile`'s Jekyll and plugins and publishes it to GitHub Pages. Repo **Settings > Pages >
Source** must be set to "GitHub Actions".

## Updating Gems and Theme

```bash
$ bundle update
```

Commit the updated `Gemfile.lock`; the deploy installs exactly those versions. The theme
version is pinned in `_config.yml` (`remote_theme`).

## Scrubbing node-red exported flows

[Scrubber](https://zachowj.github.io/node-red-contrib-home-assistant-websocket/scrubber/)

## Header Images

Posts use one of two header styles (Minimal Mistakes 4.28.1). Both span the full browser
width. Files are named `assets/images/NNNN_header.png` (or `.jpg`), numbered in post order.

### Plain image (`header.image`)

```yaml
header:
  image: /assets/images/0027_header.png
  image_description: "Alt text describing the image"
  caption: "Optional caption or photo credit"
```

The whole image is shown, scaled to the browser width; nothing is cropped. The title sits
below it.

- **Contents:** anything, including screenshots of dashboards, UIs or diagrams.
- **Dimensions:** wide and short, around **4:1** (e.g. 1920 × 480). Taller images push
  the post below the fold: a 1600 × 665 image is ~800px tall on a 1920px screen.
- **Width:** at least 1600px, ideally 1920px or more, so it isn't blurry when scaled up.
- **Text in the image:** keep it large. On a phone (~390px wide) the image shrinks to about
  a fifth of its size, so small UI text becomes unreadable. Crop to the interesting part.
- **Alt text:** always set `image_description`; it's used as the `alt` attribute.

### Overlay (`header.overlay_image`)

```yaml
header:
  overlay_image: /assets/images/0027_header.jpg
  overlay_filter: 0.5                # darkens the image; 0.3 dark images, 0.5-0.6 bright ones
  caption: "Optional photo credit"
```

The title, excerpt and buttons are drawn on top of the image, which is a CSS background
(`cover`, centred). The header's height comes from the text, so the image is cropped to
fit: about 4.5:1 on a 1920px screen, but roughly square on a phone, where only a strip from
the middle shows.

- **Contents:** photos, textures, renders or gradients with calm areas. **No screenshots,
  diagrams, logos or text**: they clash with the title.
- **Dimensions:** **3:1**, ideally 2400 × 800, at least 1920px wide.
- **Composition:** keep the left half calm (the text sits there on desktop) and the main
  subject in the middle third (the only part visible on phones).
- **Filter:** a gradient darkens only behind the text:
  `overlay_filter: linear-gradient(to right, rgba(0,0,0,0.7), rgba(0,0,0,0.1))`.
- **Alt text:** not used; screen readers skip background images. Describe the picture in
  the post if it matters.
- **Short text helps:** a long title or excerpt makes the header taller and crops more.
  `header.show_overlay_excerpt: false` hides the excerpt, `tagline:` replaces it.
- Check it at phone width (devtools responsive mode, ~390px) before publishing.

### Both styles

- **Format:** JPEG or WebP for photos, under ~300 KB. PNG only for screenshots.
- **Link previews:** the header image doubles as the social preview, cropped to ~1.91:1
  (1200 × 630). If that crop looks bad, set `header.og_image` and `header.og_image_alt`.
- **Archive thumbnails:** set `header.teaser` to use a different image on related-post cards.
