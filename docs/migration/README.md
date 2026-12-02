# Upstream import and future domain migration

Pinned source: [MinhMTV/nexalane at ea853a9](https://github.com/MinhMTV/nexalane/tree/ea853a9f6348bffb7990b3238b987684495ef641). Existing tracked files were copied from that commit; the [deployment workflow](upstream-deploy.yml.disabled) was moved out of the workflow directory so the import cannot trigger a deployment. The original source and live site were not changed. No open-source license was added. Existing artwork remains part of the site; this import does not grant downstream reuse rights. DM Sans and Manrope are fetched from Google Fonts in the source; no font binary was copied.

Verified locally with the lockfile on Node 24.22.1 (Linux arm64): Astro check had zero diagnostics, static build produced 22 pages. Runtime integration and live deployment on a new domain were not tested. No contact submission was performed.

Before switching domains: confirm DNS/TLS and final host/locale paths; set the Astro site/base policy; align canonical, hreflang, Open Graph, sitemap and robots with final URLs; preserve legacy redirects; review form processor, consent and spam controls; test actual browser navigation, mobile usability and reachability; plan a rollback. Plan design-token adoption with a visual diff, not as a prerequisite for preserving the current design.
