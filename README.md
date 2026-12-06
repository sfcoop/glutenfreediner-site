# glutenfreediner-site

Public site for the **Gluten Free Eats** iPhone app. Hosts the landing
page, privacy policy, terms of service, support page and data credits
that Apple requires when distributing via TestFlight / the App Store.

Served by GitHub Pages at <https://sfcoop.github.io/glutenfreediner-site/>.
The app source code lives in a separate private repo.

## Pages

- `/` — landing (`index.md`)
- `/privacy/` — privacy policy (`privacy.md`)
- `/terms/` — terms of service (`terms.md`; the same text is kept in the
  app repo as `docs/terms_for_site_repo.md`, so change both together)
- `/support/` — support / contact (`support.md`)
- `/data/` — data sources and credits (`data.md`)

The app links to `/privacy/` and `/terms/` from its Profile screen, and
the App Store listing links to `/privacy/` and `/support/`. Do not rename
those paths.

Built with Jekyll via GitHub Pages. Links between pages are relative, so
they work under the `/glutenfreediner-site/` project path.

## Wording rules

The app repeats what restaurants publish on their own menus. No page here
may say or imply that a restaurant or dish is safe, checked or approved,
or that a user can skip asking the staff.
