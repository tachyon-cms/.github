<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="header-dark.svg">
    <img alt="TachyonCMS: a headless CMS written in Rust." src="header-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://tachyoncms.com">Website</a> ·
  <a href="https://docs.tachyoncms.com">Docs</a> ·
  <a href="https://tachyoncms.com/blog">Blog</a> ·
  <a href="https://tachyoncms.com/roadmap">Roadmap</a> ·
  <a href="https://x.com/gotachyoncms">X</a> ·
  <a href="https://www.youtube.com/@TachyonCMS">YouTube</a> ·
  <a href="https://github.com/tachyon-cms/tachyoncms/discussions">Discussions</a>
</p>

Pick a CMS today and you usually pick a side. Some are built for developers: typed, API-first, a pleasure to code against, and baffling to whoever publishes the Tuesday newsletter. WordPress is built for that editor, and you pay for the ease in plugins, patches and page speed. We think you can have both, so we're building [TachyonCMS](https://github.com/tachyon-cms/tachyoncms): one Rust binary, one Postgres database, and an API generated from the content types you define.

It's pre-alpha. The content API works today; the admin screen is still being built, so keep it off public networks for now.

```bash
docker run --rm --network tachyon -p 127.0.0.1:3000:3000 \
  -e TACHYON_DATABASE_URL=postgres://tachyon:tachyon@tachyon-db:5432/tachyon \
  -e TACHYON_PUBLIC_URL=http://localhost:3000 \
  ghcr.io/tachyon-cms/tachyoncms:v0.4.0

curl -X POST localhost:3000/api/admin/collections \
  -H "authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' \
  -d '{"slug": "posts", "fields": [{"name": "title", "type": "text", "required": true}]}'
```

That's a content type. `POST /api/posts` adds a post, and reading them back needs no sign-in.

## Start here

- **[tachyoncms](https://github.com/tachyon-cms/tachyoncms)**: the server and the `tachyon` CLI. Signed binaries for Linux and macOS, and a Docker image.
- **[Build a blog](https://docs.tachyoncms.com/tutorials/build-a-blog/)**: the tutorial, from an empty database to posts you can read over the API.
- **[Live preview packages](https://github.com/tachyon-cms/tachyoncms#live-preview)**: `@tachyoncms/live-preview`, plus `-react` and `-vue`, so your site can show a draft before it's live.
- **[website](https://github.com/tachyon-cms/website)**: the source for tachyoncms.com and the docs. Typos welcome.

## What works today

Everything here shipped in [v0.4.0](https://github.com/tachyon-cms/tachyoncms/releases/tag/v0.4.0) or earlier:

- **Content types and fields:** text, numbers, dates, selects, relationships, groups, arrays, tabs and more, defined over the API or in [schema files](https://docs.tachyoncms.com/schema-files/).
- **Sign-in and access:** sessions, bearer tokens and scoped API keys, four roles you can add to, and [access rules](https://docs.tachyoncms.com/access-rules/) down to a single field.
- **Querying:** [filters, sorting and cursors](https://docs.tachyoncms.com/querying/), through relationships and into lists.
- **Pages and long-form text:** [blocks](https://docs.tachyoncms.com/blocks/) and [rich text](https://docs.tachyoncms.com/rich-text/), in JSON or Markdown, read back as HTML, Markdown or plain text.
- **Publishing:** [drafts](https://docs.tachyoncms.com/drafts/), [versions](https://docs.tachyoncms.com/versions/), [scheduling](https://docs.tachyoncms.com/scheduling/) and a [trash](https://docs.tachyoncms.com/trash/) you can restore from.
- **Media:** [uploads](https://docs.tachyoncms.com/uploads/) resized to AVIF and WebP, on disk, S3, R2, Azure or Google Cloud Storage.
- **Live preview, server side:** preview tokens, unsaved changes laid over a draft, and share links for people with no account.
- **Content as files:** `tachyon content push` and `pull` move Markdown and JSON between a folder and a server, images included.

## Get involved

Questions and ideas go to [Discussions](https://github.com/tachyon-cms/tachyoncms/discussions). Want to send a fix? Issues labelled [good first issue](https://github.com/search?q=org%3Atachyon-cms+label%3A%22good+first+issue%22+state%3Aopen&type=issues) and [help wanted](https://github.com/search?q=org%3Atachyon-cms+label%3A%22help+wanted%22+state%3Aopen&type=issues) are a good place to start, and [writers wanted](https://github.com/search?q=org%3Atachyon-cms+label%3A%22writers+wanted%22+state%3Aopen&type=issues) ones need no code at all. Everything between today and production-ready is on the [Road to production](https://github.com/orgs/tachyon-cms/projects/1) board: comment on an issue to take it. [CONTRIBUTING.md](https://github.com/tachyon-cms/tachyoncms/blob/main/CONTRIBUTING.md) covers the rest. Found a security problem? [Report it privately](https://github.com/tachyon-cms/tachyoncms/security/advisories/new) rather than opening an issue.
