---
technology: gatsby
title: Gatsby Development & Website Maintenance
description: >-
  Assess a Gatsby website, its content pipeline and build process. Plan new features, maintenance or migration
  around your publishing and application requirements.
route: technologies/gatsby
pageTitle: Gatsby Development & Website Maintenance
seoTitle: Gatsby Development & Website Maintenance
pageDescription: >-
  Assess a Gatsby website, its content pipeline and build process. Plan new features, maintenance or migration
  around your publishing and application requirements.
scene: web
featured: false
draft: false
features:
  - title: Content-driven websites
    description: Define templates, navigation and content sourcing for the publishing workflow.
  - title: CMS and build integration
    description: Review source plugins, schema assumptions, previews and publishing triggers.
  - title: Existing-site maintenance
    description: Assess dependencies, custom plugins and build failures before choosing an upgrade path.
  - title: Migration assessment
    description: Compare retaining Gatsby with moving to another architecture when requirements change.
steps:
  - title: Review the current site
    description: Inspect content sources, build configuration, plugin dependencies and deployment constraints.
  - title: Choose the smallest useful change
    description: Define the required templates or workflow improvements and their acceptance checks.
  - title: Validate content and builds
    description: Test representative entries, missing fields, routes, images and publishing behaviour.
  - title: Release with handover
    description: Document deployment, content publishing and any known dependencies that need monitoring.
children: []
questions:
  - question: Should we keep our existing Gatsby site?
    answer: >-
      If it meets the publishing and application needs, a targeted maintenance update may be appropriate.
      Migration should address a specific limitation rather than follow a framework trend.
  - question: Why can a content edit break a build?
    answer: >-
      Content sourcing, schema assumptions or required fields may be involved. Inspect the actual build error
      and representative content before changing the implementation.
  - question: Can you migrate a Gatsby site to Next.js?
    answer: >-
      We can assess the templates, content sources and application behaviour to define the scope. URL mapping,
      metadata and publishing workflows need validation as part of a migration.
technologies:
  - Gatsby
  - React
relatedProjects: []
curatedWorkOnly: true
ctaText: Discuss your Gatsby website
---

## Gatsby development begins with the content pipeline

A Gatsby website connects content sources to page templates and a build and deployment workflow. When planning changes, consider both the visitor experience and what happens when an editor publishes content.

## Useful assessment questions

- Which CMS or data sources feed the site?
- Which plugins and custom integrations are required?
- What triggers a build, and how are failures reported?
- How are previews, redirects and removed pages handled?
- Which journeys depend on browser-side APIs or authentication?

## Maintenance or migration?

A failing build does not by itself justify a complete rewrite. Review the dependency or content issue first. A migration may be appropriate when the required rendering, application behaviour or editorial workflow no longer fits the existing setup.

Compare [Next.js development](/technologies/nextjs) and our broader [frontend development service](/services/web-development/frontend). For a wider application change, see [legacy modernization](/solutions/digital-transformation/legacy-modernization).
