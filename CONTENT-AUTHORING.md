# Inner pages and products: editing and release notes

The existing Git-backed Decap CMS at `/admin/` now edits services, solutions, products, product documents, company pages, guides and FAQs. Markdown is the shared source for rendering, search and related content. CMS commits are deployed through the existing GitHub/Vercel workflow.

## Editing

- Services and solutions: keep `route` stable. `pageTitle` and `pageDescription` control detail pages while existing `title` and `description` can retain homepage card copy. Choose a `scene`, edit deliverables, steps and questions, and select existing technologies or portfolio projects. New routes render through the shared templates.
- Products: add a Markdown record under `content/products` or use Products in the CMS. Its filename becomes `/product/{slug}`. Set actual release status, platform, license, pricing text, official links, features and real screenshots. Empty optional URLs hide their buttons. Mark unfinished records as drafts.
- Product documents: select a product and privacy, terms, support or data-deletion. Only existing published documents create navigation and sitemap entries. Write product-specific approved copy; creating a deletion page does not implement a deletion backend.
- Guides: structured sections and Markdown body appear on the page and in the downloadable Markdown file.
- Related work: curated `relatedProjects` take priority. Otherwise existing technology/industry metadata selects relevant projects. Missing outcomes are omitted rather than invented. Improve short existing portfolio stories with verified challenge, approach and results.
- Company pages: edit existing records and retain their route. The CMS preview shows content; the deployed page shows the full SVG/GSAP layout.

## Validation

### Search landing pages

- Services and solutions have optional `seoTitle` (browser/search title) and `ctaText` (project enquiry button) fields. The visible heading remains `pageTitle`. Empty optional fields retain the existing defaults.
- Enable `curatedWorkOnly` to show only explicitly selected portfolio evidence. When enabled with no selected projects, no work section appears. Confirm project names, contribution and technologies before selecting them.
- Use **Technology page content** in the CMS to enrich an existing technology URL. Select its existing technology record, keep `route` equal to `technologies/{technology slug}`, and edit the body, features, process, FAQs and CTA. The Markdown filename must match the technology slug. The logo/catalogue record remains in the existing technology settings.
- Technology pages without an editorial record retain their existing layout. Published editorial records use the shared offering components and feed the website search index. Draft editorial records fall back to the existing technology page.
- The Rails article retains its original URL. Its commercial destination is `/services/web-development/ruby-on-rails`. Do not add project statistics or experience claims without evidence.

Run `pnpm check:content`, `pnpm check:links`, `pnpm typecheck`, `pnpm lint`, `pnpm test`, and `pnpm build`. The production build validates content relationships. Run `pnpm audit:seo` against a production build for a complete route audit. See `OPERATIONS.md` for browser checks.

Existing URLs are preserved; a later slug change needs an explicit permanent redirect.

## GPS Hunter release checklist

GPS Hunter remains not publicly released. Leave `storeUrl` empty until the real listing is available. The existing privacy and terms content has been preserved, not legally re-certified. Before release, confirm developer identity, permissions, accounts, analytics/ads/crash SDKs, data collection/retention and billing, then reconcile the policies and store disclosures with the actual app. No fake store URL is published.

## Deployment checks

Local verification does not verify Vercel secrets, production SMTP delivery, Turnstile domain configuration or authenticated GitHub CMS publishing. Confirm those on the deployed environment. No deployment, production form submission or CMS commit is performed by the local test suite.
