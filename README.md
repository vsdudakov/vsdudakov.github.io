# vsdudakov.github.io

The root of https://vsdudakov.github.io/: a page with links to the projects whose
documentation lives under it (`/fastadmin/`, `/yara-orm/`, `/kleene/`, each published by its own
repository), and what only the root of the host can hold:

- `robots.txt` and `sitemap.xml` (a sitemap index that includes the projects' own sitemaps);
- the search engines' ownership files, `yandex_*.html` (Yandex Webmaster accepts a host,
  not a path), `google*.html` and Bing's `BingSiteAuth.xml`. Do not delete them, or the
  verification is lost;
- the IndexNow key, `<32 hex>.txt`: the pages of the host are named to Yandex and Bing with it.

Served by GitHub Pages from `main` as it is (`.nojekyll`: no build).
