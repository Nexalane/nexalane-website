![Nexalane Website — localized, static marketing site for Austria, Germany and English-speaking visitors](docs/assets/hero.svg)

# Nexalane Website

[![Stage: Static site source](docs/assets/status.svg)](docs/maintaining-the-site.md)

An Astro marketing site for Nexalane Technology Consulting. It explains the consultancy's services and approach, shows illustrative automation workflows, and lets visitors estimate the capacity they might free up by automating routine work.

This checkout generates static HTML for **Austria (`/at/`)**, **Germany (`/de/`)** and **English (`/en/`)**. The root forwards visitors to Austria. There is no application server or database in this repository. The website import does not enable Pages deployment or move the upstream site to a new domain.

- **Content editors:** Start with [Edit a page across regions](docs/maintaining-the-site.md#edit-a-page-across-regions).
- **Developers and reviewers:** Follow the quickstart and try the calculator and locale-switch checks below.
- **Launch owners:** Read the [release checklist](docs/maintaining-the-site.md#release-checklist) and [upstream migration notes](docs/migration/README.md).

## Quickstart

Use Node.js **22.23.4 or newer** and npm **9.6.5 or newer** (verified on Node 24.22.1). Run these commands from the repository root:

```sh
npm ci --include=dev
npm run dev
```

Open <http://localhost:4321/at/> or use the port printed by Astro. No environment file, credentials or form activation are needed to browse. DM Sans and Manrope are normally requested from Google Fonts; the page falls back to local fonts if they are unavailable.

To test the production output, stop the development server and run:

```sh
npm run build       # Type-check, then write static files to dist/
npm run preview     # Serve those files locally
```

A complete build reports **22 pages**: the root forwarding page and seven pages in each of the three locales. Run `npm run check` for diagnostics without building. The build also writes `sitemap.xml`; use a [synthetic canonical origin](docs/maintaining-the-site.md#check-canonical-metadata-locally) to test its URL entries.

### Try two five-minute checks

1. **Check a translated route.** Open <http://localhost:4321/en/solutions/> and choose **AT** in the header (inside the menu on narrow screens). You should land on `/at/loesungen/`, not the Austrian home page. The examples describe possible workflows, not customer projects or measured results.
2. **Check the capacity estimate.** On <http://localhost:4321/en/>, set **4 hours**, **3 people**, **€50/hour** and **50%** potentially automatable. Expect **6 hours/week**, **312 hours/year** and **€15,600/year**, based on 52 weeks. The estimate updates in the browser and is not a guaranteed saving. Do not submit the contact form as a smoke test: its delivery target is external.

## How the site fits together

![Static site flow: locale copy and Astro routes feed a shared layout; the build writes localized pages and metadata; browsing and the calculator work locally, while explicit contact submissions go to an external processor](docs/assets/site-flow.svg)

1. [Page copy and localized slugs](src/content/pages.ts) and [business configuration](src/config/business.ts) supply the locale routes. [Route generation](src/pages) creates the home and detail pages; [path helpers](src/lib/paths.ts) keep navigation and language links on the corresponding page.
2. [SiteLayout](src/layouts/SiteLayout.astro) supplies shared navigation, footer and metadata. The [sitemap route](src/pages/sitemap.xml.ts) lists the locale URLs when a site origin is configured. `astro build` writes the pages and web assets to `dist/`.
3. The browser handles navigation and [calculator updates](src/components/SavingsCalculator.astro). On a contact page, the [form](src/components/ContactForm.astro) posts only after a visitor submits it, using FormSubmit rather than an Astro backend.

## Local preview

![Desktop layout of the English homepage hero: the marketing headline sits beside an illustrative workflow-status panel](docs/assets/home-desktop.jpg)

[Mobile homepage hero, captured at 390 px viewport width](docs/assets/home-mobile.jpg) · [Capture notes](docs/maintaining-the-site.md#preview-evidence)

Both captures show the English homepage hero from a local build, without the site header. They are not live-site screenshots. The separate [website mark change in PR #1](https://github.com/Nexalane/nexalane-website/pull/1) is not part of this documentation.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Astro offers to install the type-checker | Check your Node and npm versions, then run `npm ci --include=dev`. A production-only install omits `@astrojs/check`; an otherwise successful static build is not proof the checker ran. |
| Edited copy does not show up | Confirm you are in the intended region. `npm run preview` serves the last build, so rebuild after editing (or use `npm run dev`). |
| Local sitemap has no URLs | The default local build has no site origin; [build with a synthetic `SITE_URL`](docs/maintaining-the-site.md#check-canonical-metadata-locally). |
| Pages-style metadata repeats the repository path | This is a known mismatch in the current import's shared layout under a non-root base. See the [subpath caveat](docs/maintaining-the-site.md#hosting-and-base-paths) before choosing a hosting configuration. |
