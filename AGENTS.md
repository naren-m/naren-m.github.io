# AGENTS.md

Jekyll digital garden at `https://naren-m.github.io/`, built on the
[digital-garden-jekyll-template](https://github.com/maximevaillancourt/digital-garden-jekyll-template).
Most content lives in the `literature-notes/` git submodule (a LogSeq vault).

## Where content goes

The repo is an LLM Wiki in three layers:

- Raw/source: `literature-notes/content/media/`, `content/research/`, `assets/`. Keep sources and citations intact.
  Don't rewrite a raw capture into an evergreen claim.
- Wiki: durable notes in `literature-notes/content/domains/...` and `content/people/...`, surfaced through `_notes/`.
- Schema: this file plus `literature-notes/AGENTS.md` and `literature-notes/RULES.md`.
  `RULES.md` wins on any content decision.

Read `literature-notes/AGENTS.md` and `RULES.md` before you touch note content.
Canonical knowledge edits go in `literature-notes/`. Edit `_notes/` directly only for a root-site landing page or a
Jekyll-only change.

## Wiki workflows

- Ingest a source: source details stay in a literature or research note. Update existing permanent notes before
  creating new ones. A new permanent note is one atomic idea in naren's own words. Link source, permanent notes,
  people and domain pages. Update `literature-notes/INDEX.md` when navigation or major coverage changes.
- Answer a query: start at `literature-notes/INDEX.md`, then `rg` over `literature-notes/` and `_notes/`.
  Answer from the wiki first. Use web search only for current facts or a clear gap.
  Offer to file reusable synthesis as a research or permanent note.
- Lint the wiki: look for duplicate permanent notes, orphans, missing links, stale claims, and source notes promoted
  to permanent. Prefer small fixes.

## How content reaches production

- Locally, `_notes/` holds symlinks into `literature-notes/`. CI does not use them.
  `.github/workflows/deploy-digital-garden.yml` deletes the symlinks and copies specific submodule folders into
  `_notes/`.
- `_config.yml` excludes `literature-notes/`, so a folder missing from the workflow's copy list is not published.
  That is deliberate for journals and templates.
- When you add or move a top-level folder in `literature-notes/`, update both the symlink-removal loop and the
  `cp -r` list in the workflow.
- `_notes/people/Naren.md` is excluded on purpose: it is written for agents, not the public site.
- The site deploys through GitHub Actions, not classic GitHub Pages, because Pages safe mode blocks the custom
  `_plugins/`. Wikilinks, backlinks and the graph all depend on those plugins.
  Repo Settings → Pages → Source must stay on "GitHub Actions".

## Build and check

- `bundle exec jekyll serve --trace` (local, port 4000) or `bundle exec jekyll build --trace`.
- Run a build after any structural content or plugin change.
- After a fresh clone: `git submodule update --init` before building.
- Broken wikilinks render greyed out. They are not a build failure.
- To verify a change, check the homepage's recently updated list, the graph, wikilink hover previews and backlinks.
