# Alex Hagiopol’s website

## Preview locally

With Ruby and Bundler installed, run:

```sh
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000`. Run `JEKYLL_ENV=production bundle exec jekyll build`
to generate the production build in `_site/`.

## Edit the site

- Edit [`_pages/about.md`](_pages/about.md) for the homepage.
- Add a dated Markdown file in [`_posts/`](_posts/) for a new post. Use
  `YYYY-MM-DD-title.md` and follow an existing post’s front matter. Set an
  explicit `permalink` to follow the existing `/posts/YYYY/MM/slug/` pattern.
  The Posts page lists new posts automatically.
- Add a Markdown file to [`_pages/`](_pages/) for a standalone page. Give it a
  title and a permalink, and add it to [`_data/navigation.yml`](_data/navigation.yml)
  if it belongs in the header.
- Start with [`assets/css/main.scss`](assets/css/main.scss) and
  [`_sass/_variables.scss`](_sass/_variables.scss) to change styling. Shared
  markup lives in [`_layouts/`](_layouts/) and [`_includes/`](_includes/).
