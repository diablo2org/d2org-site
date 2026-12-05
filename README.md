<p align="center">
  <img src="app/icon.png" alt="diablo2.org" width="128">
</p>

<h1 align="center">diablo2.org</h1>

<p align="center">
  <b>The modern guide to classic Diablo II.</b><br>
  Everything you need to play, mod, understand and explore legacy Diablo II, in one open-source Next.js site.
</p>

<p align="center">
  <a href="https://diablo2.org"><img alt="Live site: diablo2.org" src="https://img.shields.io/badge/live-diablo2.org-8f3131?style=for-the-badge"></a>
  <a href="https://github.com/diablo2org/d2org-site/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/diablo2org/d2org-site?style=for-the-badge&color=e0731f"></a>
  <a href="package.json"><img alt="Next.js 16" src="https://img.shields.io/badge/next.js-16-000000?style=for-the-badge"></a>
  <br>
  <img alt="Play, mods, servers, tools, modding, knowledge base" src="https://img.shields.io/badge/Play%20%C2%B7%20Mods%20%C2%B7%20Servers%20%C2%B7%20Tools%20%C2%B7%20Modding%20%C2%B7%20Knowledge-6e7681?style=for-the-badge">
</p>

<p align="center">
  <a href="https://diablo2.org"><img alt="Visit diablo2.org" src="https://img.shields.io/badge/%E2%96%B6%20Visit-diablo2.org-8f3131?style=for-the-badge&labelColor=5c0202" height="44"></a>
</p>

<p align="center">
  <a href="#develop">Develop</a> ·
  <a href="#where-things-live">Where things live</a> ·
  <a href="#adding-content">Adding content</a> ·
  <a href="#accuracy">Accuracy</a> ·
  <a href="#phrozen-keep-import">Phrozen Keep import</a>
</p>

---

The site has sections for Play, Mods, Servers, Tools, Modding, Downloads, Knowledge and Archive. Articles are MDX files, the directories (mods, servers, tools, versions, communities) are typed TypeScript data, and the knowledge base is the Phrozen Keep's articles, archived as plain markdown.

## Develop

```sh
npm install
npm run dev
```

The site runs at http://localhost:3000.

| Command | What it does |
|---|---|
| `npm run dev` | Run the dev server with live reload |
| `npm run check` | Fail on broken `related` refs and broken internal links |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run `tsc --noEmit` |
| `npm run build` | Build the site for production |
| `npm run start` | Serve the production build |

Settings are environment variables, all optional:

| Variable | What it does | Default |
|---|---|---|
| `NEXT_PUBLIC_SITE_URL` | The site's public URL. | `https://diablo2.org` |
| `NEXT_PUBLIC_REPO_URL` | The GitHub repo. Setting it turns on "Edit this page on GitHub" links. | not set |
| `NEXT_PUBLIC_REPO_BRANCH` | The branch those links edit. | `main` |

## Where things live

| Path | What |
|---|---|
| `content/{play,guides,modding,history}/*.mdx` | Articles. The file name is the URL slug. |
| `data/{mods,servers,tools,versions,communities}.ts` | Structured directory entries, typed by `lib/types.ts`. |
| `lib/relationships.ts` | Cross-links between pages. |
| `lib/search.ts` | Builds the client-side search index from content and data. |
| `components/mdx.tsx` | Components usable in MDX: `Callout`, `RendererTable`, `VersionSummary`, `ToolGrid`, `ServerGrid`, `Status`. |
| `app/api/*` | Static JSON of the directory data. |
| `content/kb/<category>/*.md` | The knowledge base archived from the Phrozen Keep. Plain markdown, not MDX. Generated, then edited by hand. |
| `content/kb/categories.json` | Knowledge base categories. The mapping lives in `scripts/keep-import/categories.ts`. |
| `data/keep-redirects.json` | Old d2mods.info knowledge base URLs and their new paths, for redirects on the Keep's side. |
| `public/ai/skills/` | Claude Code skills served from the site. |

## Adding content

### Articles

Add an `.mdx` file to one of the `content/` sections. MDX is rendered by next-mdx-remote with JS expressions blocked, so pass only string props to MDX components.

```yaml
title: Running Diablo II on Linux
summary: One sentence, shown under the title and in search.
order: 3                     # sort order within the section
updated: 2026-09-26
versions: ["1.13c", "1.14d"] # "Works with" badges
notVersions: ["1.14d"]       # "Not compatible with" badges
related: ["play:steam-deck", "tool:d2dx"]
keywords: ["wine", "proton"] # search-only terms
lastVerified: 2026-09        # omit until someone has checked it against sources
sources:
  - { label: "Project README", url: "https://..." }
```

### Directory entries

Add an entry to the matching file in `data/`. Its type in `lib/types.ts` lists the fields. Leave out any field you don't know.

### Cross-links

Declare `related: ["tool:d2gl", ...]` on one side and both pages show the link.

Ref kinds: `mod`, `server`, `tool`, `version`, `play`, `guide`, `modding`, `history`, `community`, `kb`. A `kb` ref is `kb:<category>/<slug>`.

### Writing style

Plain and specific, with sentence-case headings, no em dashes and straight quotes. Stay project-neutral: facts and differences, not rankings.

Run `npm run check` after touching content or data. It fails on `related` refs that point at nothing and on internal links that don't match a known page.

## Accuracy

All current content is seed data. Anything without `lastVerified` shows a "Not yet verified" notice.

- Never invent facts in `data/*.ts` or `content/`.
- When you check an entry against its sources, add `sources` and `lastVerified`. Only set `lastVerified` when the claims have been checked against the listed sources.
- Leave unknown fields out rather than guessing. The UI shows "?" or hides them.

## Phrozen Keep import

`scripts/keep-import` reads a restored copy of the Keep's phpBB database. Never point it at production.

```sh
docker run -d --name keepdb -e MYSQL_ROOT_PASSWORD=... -e MYSQL_DATABASE=keep -p 127.0.0.1:33066:3306 mysql:8.0
docker exec -i keepdb mysql -uroot -p... keep < dump.sql
export KEEP_DB_URL=mysql://root:...@127.0.0.1:33066/keep
```

| Command | What it does |
|---|---|
| `npx tsx scripts/keep-import/export-kb.ts` | Rewrite `content/kb` and `data/keep-redirects.json` |
| `npx tsx scripts/keep-import/localise-images.ts <backup public_html>` | Copy article images into `public/kb/img` |
| `npx tsx scripts/keep-import/tidy-kb.ts` | Tidy callouts, duplicate titles and shouted headings |
| `npx tsx scripts/keep-import/export-downloads.ts out.json [files-dir] [azure-dir]` | Write the download manifest, kept outside the repo |
| `npx tsx scripts/keep-import/publish-downloads.ts out.json` | Write `data/keep-downloads.json` for `/downloads` |

Re-running `export-kb.ts` replaces `content/kb` completely, so hand edits to imported articles are lost. Once editing starts, stop re-running it.

Only published articles are exported. The database dump contains private messages, emails and password hashes, so keep it out of the repo.
