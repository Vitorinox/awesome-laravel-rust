# Awesome Laravel Rust

A curated list of crates, tools and articles for Laravel Rust, the Rust web framework from Laravel announced on 1 December 2026. The list covers third-party crates that depend on the `laravel-rust` crate, plus the official projects. Entries are grouped by what a developer looks for and sorted alphabetically inside each group. No entry is ranked or recommended over another. Descriptions are taken from each crate's own description. To add a crate, see [CONTRIBUTING.md](CONTRIBUTING.md).

Not affiliated with or endorsed by Laravel. Laravel is a trademark of Laravel Holdings Inc.

## Contents

- [Official](#official)
- [Mail](#mail)
- [Notifications and messaging](#notifications-and-messaging)
- [Database and models](#database-and-models)
- [Auth and security](#auth-and-security)
- [Payments](#payments)
- [Media and files](#media-and-files)
- [Admin and UI](#admin-and-ui)
- [Deployment and hosting](#deployment-and-hosting)
- [Developer tools and testing](#developer-tools-and-testing)
- [Observability](#observability)
- [Other](#other)
- [Articles and announcements](#articles-and-announcements)

## Official

- [Laravel Rust framework](https://crates.io/crates/laravel-rust) - The `laravel-rust` crate: a full-stack Rust web framework. Source: [laravel/rust-framework](https://github.com/laravel/rust-framework).
- [Starter application](https://github.com/laravel/rust) - Laravel Rust starter application.
- [Flux React starter kit](https://github.com/laravel/laravel-rust-flux-react) - A Laravel Rust and Flux React skeleton with authentication.
- [Laravel Cloud starter for Rust](https://github.com/laravel/cloud-starter-laravel-rust) - Laravel Cloud starter repository for a Laravel Rust application.
- [Laravel CLI](https://laravel.com/rust/docs/installation) - Installation instructions for the Laravel CLI, used to create a Laravel Rust application.
- [Documentation](https://laravel.com/rust/docs) - Official Laravel Rust documentation.
- [Laravel Cloud for Rust](https://laravel.com/cloud/rust) - Laravel Cloud page for Rust applications.
- [inertia-laravel-rust](https://crates.io/crates/inertia-laravel-rust) - The Inertia.js server-side protocol for Rust, with a framework-agnostic core and an Axum adapter. Source: [inertiajs/inertia-laravel-rust](https://github.com/inertiajs/inertia-laravel-rust).
- [laravel-vite-rust](https://crates.io/crates/laravel-vite-rust) - Vite asset tags for server-rendered HTML, from the dev server or the build manifest. Source: [laravel/vite-rust](https://github.com/laravel/vite-rust).

## Mail

- [lettermint-laravel](https://crates.io/crates/lettermint-laravel) - Lettermint driver: send email, use the Lettermint API and receive verified webhooks. [Repository](https://github.com/lettermint/lettermint-laravel-rust). By bjarn.
- [smtp-for-laravel](https://crates.io/crates/smtp-for-laravel) - SMTP mail transport: send through any SMTP server. [Repository](https://github.com/teneo-be/smtp-for-laravel). By teneo-be.
- [spatie-laravel-mailcoach-mailer](https://crates.io/crates/spatie-laravel-mailcoach-mailer) - Send transactional email using Mailcoach. [Repository](https://github.com/spatie/laravel-mailcoach-mailer-rust). By freekmurze.
- [spatie-laravel-mailcoach-sdk](https://crates.io/crates/spatie-laravel-mailcoach-sdk) - Work with the Mailcoach API. [Repository](https://github.com/spatie/laravel-mailcoach-sdk-rust). By freekmurze.

## Notifications and messaging

- [spatie-laravel-webhook-client](https://crates.io/crates/spatie-laravel-webhook-client) - Receive webhooks. [Repository](https://github.com/spatie/laravel-webhook-client-rust). By freekmurze.
- [spatie-laravel-webhook-server](https://crates.io/crates/spatie-laravel-webhook-server) - Send signed webhooks. [Repository](https://github.com/spatie/laravel-webhook-server-rust). By freekmurze.

## Database and models

- [laravel-cross-model-search](https://crates.io/crates/laravel-cross-model-search) - Search several models at once and get one ordered, paginated list of mixed models. [Repository](https://github.com/protonemedia/laravel-rust-cross-model-search). By pascalbaljet.
- [laravel-money](https://crates.io/crates/laravel-money) - A currency-safe Money type with database columns, validation and template formatting. [Repository](https://github.com/RanaMoizHaider/laravel-money). By RanaMoizHaider.
- [laravel-mongodb](https://crates.io/crates/laravel-mongodb) - MongoDB documents, a typed query builder, and cache, session, queue, auth and validation drivers. [Repository](https://github.com/lewislewin/laravel-mongodb). By lewislewin.
- [spatie-laravel-activitylog](https://crates.io/crates/spatie-laravel-activitylog) - Record application activities and model changes. [Repository](https://github.com/spatie/laravel-activitylog-rust). By freekmurze.
- [spatie-laravel-backup](https://crates.io/crates/spatie-laravel-backup) - Back up application files and databases, clean old backups and monitor their health. [Repository](https://github.com/spatie/laravel-backup-rust). By freekmurze.
- [spatie-laravel-query-builder](https://crates.io/crates/spatie-laravel-query-builder) - Allowlisted request filters, sorts, includes and sparse fields for relational models. [Repository](https://github.com/spatie/laravel-query-builder-rust). By freekmurze.
- [spatie-laravel-tags](https://crates.io/crates/spatie-laravel-tags) - Add tags to your models. [Repository](https://github.com/spatie/laravel-tags-rust). By freekmurze.
- [spatie-laravel-translatable](https://crates.io/crates/spatie-laravel-translatable) - JSON-backed model translations. [Repository](https://github.com/spatie/laravel-translatable-rust). By freekmurze.

## Auth and security

- [laravel-cloudflare-zero-trust](https://crates.io/crates/laravel-cloudflare-zero-trust) - Cloudflare Access (Zero Trust) authentication. [Repository](https://github.com/returnearly/laravel-rust-cloudflare-zero-trust). By tomschlick.
- [laravel-rust-disposable-email](https://crates.io/crates/laravel-rust-disposable-email) - Detect and block disposable email addresses. [Repository](https://github.com/eramitgupta/laravel-rust-disposable-email). By eramitgupta.
- [laravel-rust-pbac](https://crates.io/crates/laravel-rust-pbac) - Policy-based access control: roles, permissions, organisation-scoped authorization and decision traces. [Repository](https://github.com/kirchDev/laravel-rust-pbac). By TitusKirch.
- [laravel-xss-protection](https://crates.io/crates/laravel-xss-protection) - Middleware that sanitizes request input against cross-site scripting. [Repository](https://github.com/protonemedia/laravel-rust-xss-protection). By pascalbaljet.
- [spatie-laravel-honeypot](https://crates.io/crates/spatie-laravel-honeypot) - Prevent spam submitted through forms. [Repository](https://github.com/spatie/laravel-honeypot-rust). By freekmurze.
- [spatie-laravel-permission](https://crates.io/crates/spatie-laravel-permission) - Associate users with roles and permissions. [Repository](https://github.com/spatie/laravel-permission-rust). By freekmurze.
- [spatie-laravel-suspicious-login](https://crates.io/crates/spatie-laravel-suspicious-login) - Detect unusual logins and warn your users. [Repository](https://github.com/spatie/laravel-suspicious-login-rust). By freekmurze.

## Payments

- [spatie-laravel-stripe-webhooks](https://crates.io/crates/spatie-laravel-stripe-webhooks) - Handle Stripe webhooks. [Repository](https://github.com/spatie/laravel-stripe-webhooks-rust). By freekmurze.
- [vatly-laravel-rust](https://crates.io/crates/vatly-laravel-rust) - Vatly billing: a service provider, database-backed billing records, a verified webhook route and a Billable trait. [Repository](https://github.com/vatly/vatly-rust). By sandervanhooft.

## Media and files

- [kolay-xlsx-stream-laravel](https://crates.io/crates/kolay-xlsx-stream-laravel) - Integration for kolay-xlsx-stream: stream XLSX exports as downloads or to a disk (S3 multipart), constant memory. [Repository](https://github.com/turgutahmet/kolay-xlsx-stream-rs). By turgutahmet.
- [laravel-ffmpeg](https://crates.io/crates/laravel-ffmpeg) - FFmpeg with FFprobe support. [Repository](https://github.com/protonemedia/laravel-rust-ffmpeg). By pascalbaljet.
- [spatie-laravel-medialibrary](https://crates.io/crates/spatie-laravel-medialibrary) - Associate files and image conversions with application models. [Repository](https://github.com/spatie/laravel-medialibrary-rust). By freekmurze.
- [spatie-laravel-og-image](https://crates.io/crates/spatie-laravel-og-image) - Generate Open Graph images from HTML templates. [Repository](https://github.com/spatie/laravel-og-image-rust). By freekmurze.
- [spatie-laravel-pdf](https://crates.io/crates/spatie-laravel-pdf) - Create PDFs from HTML and application views. [Repository](https://github.com/spatie/laravel-pdf-rust). By freekmurze.
- [typst-laravel](https://crates.io/crates/typst-laravel) - Typst PDFs and images rendered in-process, without Chrome. [Repository](https://github.com/doganarif/typst-laravel). By doganarif.

## Admin and UI

- [april-ui-rust](https://crates.io/crates/april-ui-rust) - April UI components for Laravel Rust and MiniJinja. [Repository](https://github.com/yungifez/april-ui-rust). By yungifez.
- [spatie-laravel-markdown](https://crates.io/crates/spatie-laravel-markdown) - Render Markdown with heading anchors and highlighted code. [Repository](https://github.com/spatie/laravel-markdown-rust). By freekmurze.

## Deployment and hosting

- [brewless-laravel](https://crates.io/crates/brewless-laravel) - Runs a Laravel Rust application on Brewless: release, schedule and queue routes, trust in the edge, edge caching and mail over SMTP. [Repository](https://github.com/brewless/laravel-rust). By Jaspur.
- [oxidize-laravel](https://crates.io/crates/oxidize-laravel) - Run a Laravel PHP app and a Laravel Rust app side by side, and move routes to Rust one at a time. [Repository](https://github.com/jakub-lipinski/oxidize-for-laravel). By jakub-lipinski.

## Developer tools and testing

- [laravel-docs](https://crates.io/crates/laravel-docs) - A documentation site and API reference: Markdown guides, an OpenAPI document built from your routes, and plain-text pages for AI agents. [Repository](https://github.com/RanaMoizHaider/laravel-docs). By RanaMoizHaider.
- [laravel-rust-lens](https://crates.io/crates/laravel-rust-lens) - Extensible developer inspector toolbar. [Repository](https://github.com/CodeWithDennis/laravel-rust-lens). By CodeWithDennis.
- [spatie-laravel-package-tools](https://crates.io/crates/spatie-laravel-package-tools) - Tools for creating Laravel Rust packages. [Repository](https://github.com/spatie/laravel-package-tools-rust). By freekmurze.

## Observability

- [flareapp-laravel](https://crates.io/crates/flareapp-laravel) - Connects Flare to Laravel Rust: errors, logs and traces. [Repository](https://github.com/spatie/flare-client-rust). By freekmurze.
- [laravel-log-viewer](https://crates.io/crates/laravel-log-viewer) - A log viewer. [Repository](https://github.com/RanaMoizHaider/laravel-log-viewer). By RanaMoizHaider.
- [simplestats-laravel-rust-client](https://crates.io/crates/simplestats-laravel-rust-client) - Server-side SimpleStats analytics: visitors, registrations, logins, payments and page views. [Repository](https://github.com/simplestats-io/laravel-rust-client). By Sairahcaz.
- [spatie-laravel-analytics](https://crates.io/crates/spatie-laravel-analytics) - Retrieve Google Analytics data. [Repository](https://github.com/spatie/laravel-analytics-rust). By freekmurze.
- [spatie-laravel-health](https://crates.io/crates/spatie-laravel-health) - Application health checks, history, notifications and monitoring endpoints. [Repository](https://github.com/spatie/laravel-health-rust). By freekmurze.
- [spatie-laravel-schedule-monitor](https://crates.io/crates/spatie-laravel-schedule-monitor) - Monitor scheduled tasks. [Repository](https://github.com/spatie/laravel-schedule-monitor-rust). By freekmurze.

## Other

- [atoms-callbacks](https://crates.io/crates/atoms-callbacks) - Signed Atoms callbacks, nonce storage and typed jobs. [Repository](https://github.com/AtomsPHP/atoms). By dabernathy89.
- [atoms-laravel](https://crates.io/crates/atoms-laravel) - Atoms service provider and HTTP transport. [Repository](https://github.com/AtomsPHP/atoms). By dabernathy89.
- [durable-workflow-laravel](https://crates.io/crates/durable-workflow-laravel) - Integration for the Durable Workflow Rust SDK. [Repository](https://github.com/durable-workflow/sdk-rust). By rmcdaniel.
- [laravel-localization](https://crates.io/crates/laravel-localization) - Translations, ICU plural rules, locale detection, localized validation messages and translated routes. [Repository](https://github.com/RanaMoizHaider/laravel-localization). By RanaMoizHaider.
- [laravel-toon-rust](https://crates.io/crates/laravel-toon-rust) - Encode and decode TOON (Token-Oriented Object Notation) v4.1, a compact alternative to JSON. [Repository](https://github.com/mischasigtermans/laravel-toon-rust). By mischasigtermans.
- [laravel-user-agent-rust](https://crates.io/crates/laravel-user-agent-rust) - Browser, platform, device and robot detection from the user agent. [Repository](https://github.com/mischasigtermans/laravel-user-agent-rust). By mischasigtermans.
- [spatie-laravel-feed](https://crates.io/crates/spatie-laravel-feed) - Generate Atom, RSS and JSON feeds. [Repository](https://github.com/spatie/laravel-feed-rust). By freekmurze.
- [spatie-laravel-missing-page-redirector](https://crates.io/crates/spatie-laravel-missing-page-redirector) - Redirect missing pages. [Repository](https://github.com/spatie/laravel-missing-page-redirector-rust). By freekmurze.
- [spatie-laravel-responsecache](https://crates.io/crates/spatie-laravel-responsecache) - Cache HTTP responses with configurable profiles. [Repository](https://github.com/spatie/laravel-responsecache-rust). By freekmurze.
- [spatie-laravel-site-search](https://crates.io/crates/spatie-laravel-site-search) - Search the rendered pages of your site. [Repository](https://github.com/spatie/laravel-site-search-rust). By freekmurze.
- [spatie-laravel-sitemap](https://crates.io/crates/spatie-laravel-sitemap) - Create and generate XML sitemaps. [Repository](https://github.com/spatie/laravel-sitemap-rust). By freekmurze.

## Articles and announcements

- [Introducing Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust) - Laravel Blog, 1 December 2026.
- [Laravel Rust and Laravel Cloud for every framework](https://laravel.com/blog/laravel-rust-and-laravel-cloud-for-every-framework) - Laravel Blog.
- [Laravel Rust benchmark](https://laravel.com/blog/laravel-rust-benchmark) - Laravel Blog.
- [Laravel Rust: A New Rust Web Framework From Laravel](https://laravel-news.com/laravel-rust) - Laravel News.
- [We've brought our packages to Rust](https://spatie.be/blog/weve-brought-our-packages-to-rust) - Spatie.
- [Laravel Rust support in Flare](https://flareapp.io/blog/laravel-rust-support-in-flare) - Flare.

---

Maintained by [Teneo](https://www.teneo.be/?utm_source=github&utm_medium=readme&utm_campaign=awesome-laravel-rust).
