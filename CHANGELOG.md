# Changelog

Notable changes to LDMF, drawn from the git history on `master`. The project does not use tagged releases. Dates are the commit dates.

## 2025-03-20

- README covering overview, features, install, and layout.
- `index.html` metadata, favicon links, web manifest, and structured data.

## 2025-02-24

- Visual refresh of the site (“graphical upgrade”).

## 2025-01-03

- Home page and campaign content landed.
- News moved off a browser-side NewsAPI key onto the Express proxy.
- Proxy gained CORS for `https://ldmf.onrender.com`, a short `/api/news` feed, and a larger `/api/newss` feed.
- Article cards tolerate missing descriptions and images.

## 2024-12-30

- Copy updates across page bodies.

## 2024-12-29

- Repository restored as the Vue application and `server/` proxy.
