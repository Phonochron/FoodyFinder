# FoodyFinder

> A food-discovery interface prototype for browsing sample dishes and reviews.

FoodyFinder presents a sample food catalog with search, filtering and sorting controls, tags, and links to individual dish reviews. The repository contains a static HTML, CSS, and JavaScript interface.

## Explore the prototype

- Browse sample food suggestions and review pages.
- Use the search field and sorting controls to explore the displayed catalog.
- Inspect the login and sign-up interface screens included in the prototype.

## Project structure

```text
revisi hci/
  index.html    Landing page
  html/         Additional interface pages
  css/          Stylesheets
  js/           Client-side scripts
  assets/       Images and other assets
```

## Run locally

Serve the contents of `revisi hci/` from a local web server root. For example:

```sh
cd "revisi hci"
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). The project uses root-relative links; serving from the indicated directory keeps those links relative to the server root. Some image or stylesheet paths should be checked against the served layout if an asset does not load.

## Scope

This is a static interface prototype with sample content. Do not treat the sample listings or interface screens as evidence of a live restaurant service or production authentication.
