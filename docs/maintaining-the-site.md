# Maintaining the website

[Back to the README](../README.md) · [Upstream import and domain migration](migration/README.md)

## Edit a page across regions

Use the logical page key to find the content and its corresponding regional URLs:

| Page key | Austria | Germany | English |
| --- | --- | --- | --- |
| `home` | `/at/` | `/de/` | `/en/` |
| `services` | `/at/leistungen/` | `/de/leistungen/` | `/en/services/` |
| `solutions` | `/at/loesungen/` | `/de/loesungen/` | `/en/solutions/` |
| `process` | `/at/vorgehen/` | `/de/vorgehen/` | `/en/approach/` |
| `about` | `/at/ueber-uns/` | `/de/ueber-uns/` | `/en/about/` |
| `contact` | `/at/kontakt/` | `/de/kontakt/` | `/en/contact/` |
| `legal` | `/at/impressum/` | `/de/impressum/` | `/en/legal/` |

For example, to revise the Solutions page introduction, update `content.at.pages.solutions.intro`, `content.de.pages.solutions.intro` and `content.en.pages.solutions.intro` in [pages.ts](../src/content/pages.ts). The workflow cards themselves come from [PracticalProjects.astro](../src/components/PracticalProjects.astro), not the page introduction. Treat examples and estimates as illustrative; publish customer references, quotations or results only after verification and permission.

The [home](../src/pages/%5Blang%5D/index.astro) and [detail](../src/pages/%5Blang%5D/%5B...slug%5D.astro) templates also contain regional UI labels and page descriptions. For a link, pass the logical key to `pagePath(lang, key)` rather than hard-coding a slug: the helper reads `slugs` from [pages.ts](../src/content/pages.ts) and prefixes Astro's base. The separate `site.localePaths` in [business.ts](../src/config/business.ts) does not drive routing. Treat URL changes as migrations: check navigation, language switches, canonical tags and sitemap, and preserve old URLs via a redirect plan.

Run `npm run build` after the edit, open the matching pages at narrow and desktop widths, and use the locale links to confirm they preserve the current page. For navigation changes, try Tab from the page start and exercise the mobile menu with keyboard and touch.

## Check canonical metadata locally

From the repository root (after `npm ci --include=dev`):

```sh
SITE_URL=https://example.com npm run build
node --input-type=module -e "import {readFileSync as read} from 'node:fs'; const html = read('dist/en/solutions/index.html', 'utf8'); console.log(html.match(/<link[^>]+(?:canonical|hreflang)[^>]*>/g).join('\n')); console.log((read('dist/sitemap.xml', 'utf8').match(/<loc>/g) ?? []).length + ' sitemap URLs');"
```

Expect the English canonical `https://example.com/en/solutions/`, alternates for `de-DE`, `de-AT`, `en` and `x-default` (Austria), and **21 sitemap URLs**. The root forwarding document is not a sitemap entry. This is a local build-time check: it does not visit the example domain or deploy anything.

## Hosting and base paths

[Astro configuration](../astro.config.mjs) derives the build origin and base independently. Set `SITE_URL` in the build environment for an approved canonical origin; the supplied origin switches this project's base to `/`. Without `SITE_URL`, a build with `GITHUB_REPOSITORY=owner/repository` derives the GitHub Pages origin. If `GITHUB_ACTIONS` is also set and the repository is not a user site, the base becomes `/repository/`. A plain local build uses base `/` with no configured origin. See [.env.example](../.env.example) for the variable name and prefer passing it explicitly for local checks.

**Known subpath caveat:** `pagePath()` already includes the base. [SiteLayout](../src/layouts/SiteLayout.astro) adds it again when it builds canonical, hreflang and `og:url` values. With a synthetic Pages-style base of `/example-project/`, the layout emits `/example-project/example-project/en/solutions/` while the sitemap emits `/example-project/en/solutions/`. Do not treat the non-root configuration as ready for release until the metadata agrees with the navigation and sitemap. This documentation does not change runtime code.

The original [Austrian](https://minh-vuong.de/nexalane/at/), [German](https://minh-vuong.de/nexalane/de/) and [English](https://minh-vuong.de/nexalane/en/) URLs belong to the upstream website, not a deployment promise for this checkout. The imported [historical Pages workflow](migration/upstream-deploy.yml.disabled) is intentionally disabled. If a separate release authorizes Pages, review the workflow before selecting **Settings → Pages → Build and deployment → GitHub Actions**. Verify the approved custom hostname and DNS ownership before changing DNS or TLS. See [GitHub's custom-domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site); the upstream README's proposed host was `nexalanetech.com`, not a verified domain configuration here.

## Release checklist

- Verify the legal company name, service address, applicable registration/tax details and approved public contact values in [business.ts](../src/config/business.ts). Empty values do not appear in the legal template.
- Confirm current FormSubmit activation and retention requirements with the release owner and review the privacy notice, consent and spam controls. The [contact form](../src/components/ContactForm.astro) points to a real configured recipient and is not a sandbox. Keep local verification read-only; any end-to-end delivery test needs separate approval and a safe test setup.
- Decide whether to retain externally loaded Google Fonts or plan an approved self-hosted alternative with font notices. Recheck keyboard focus and the mobile menu on the final host.
- Check redirects from old URLs, canonical/hreflang/social URLs, page language, `robots.txt`, sitemap and TLS together on the final host. Verify ownership before submitting the sitemap in Search Console. Review the [rollback and migration items](migration/README.md).

## Preview evidence

[Desktop hero, 1440 px wide](assets/home-desktop.jpg) · [Mobile hero, 390 px wide](assets/home-mobile.jpg)

The images show the hero section of the locally built English homepage in Chromium 156 on Linux, excluding the site header. Outbound requests were blocked, so the captures use fallback fonts. The workflow graphic is illustrative; no form was submitted or customer information entered. These captures do not verify production deployment, network fonts, assistive technology or physical devices.
