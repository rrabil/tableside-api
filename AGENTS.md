# AGENTS.md

Standing context for AI agents that work in this repo.

> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

## About this project

Tableside API: sample documentation for a collection of endpoints that developers can use to build a restaurant ordering and management app. The site is a draft. The docs are moving toward the [Diataxis](https://diataxis.fr) framework: tutorials, how-to guides, reference, and explanation.

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- The live site is https://tableside-api.richardrabil.com. Mintlify publishes each push to `main`. It also makes `llms.txt` and a Markdown version of each page, for example `/quickstart.md`.
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

It uses two shared repos:

- The [Docs That Work Kit](https://github.com/rrabil/docs-that-work-kit) gives the repo its weekly changelog job and its weekly link check.
- The [skills library](https://github.com/rrabil/skills) gives AI agents the writing and review skills.

## Where things are

| Path | What it holds |
|---|---|
| `index.mdx`, `quickstart.mdx`, `api-flows/` | The pages |
| `docs.json` | Site settings and the page order. Its `contextual` setting turns on Mintlify's own menu for AI tools. |
| `style.css` | Custom styles. Mintlify loads this file on every page. It hides the description under the title on the home page. |
| `.mintignore` | Files that Mintlify keeps off the public site |
| `sample.meta.yml` | Facts about the sample. The portfolio copies this file. |
| `CHANGELOG.md` | The full record of changes. The weekly job writes it. |
| `release-notes.yml` | Settings for the weekly changelog job |
| `lychee.toml` | Settings for the weekly link check |
| `.vale.ini` | Settings for Vale, which checks spelling and the Google writing style in the pages and `README.md` |
| `styles/config/vocabularies/Tableside/accept.txt` | Project words that Vale accepts as correct |
| `.vscode/` | Settings for the Vale extension in VS Code. They download the Google style when VS Code starts. |
| `.github/workflows/` | Three workflows. See [Workflows](#workflows). |
| `.github/release.yml`, `.github/pull_request_template.md` | Copies from the kit. The template has the `Release note:` line. |
| `checks/kit-updates/` | The weekly check for changes in the kit and the skills library. See its `README.md`. |
| `.claude/settings.json` | Turns on the `docs` and `dev` plugins from the skills library. `autoUpdate` is on, so Claude Code gets new versions by itself. Other agents can use `npx skills add rrabil/skills`. |
| `.agents/skills/`, `.claude/skills/`, `skills-lock.json` | The Mintlify skill and its version record |

## Workflows

| File | When it runs | What it does |
|---|---|---|
| `release-notes.yml` | Mondays | Calls the kit's weekly job. The job adds merged changes to `CHANGELOG.md` and opens one pull request from the branch `release-notes/next`. A person reviews and merges it. |
| `links-weekly.yml` | Mondays | Calls the kit's link check of the live site. Opens one issue, with the label `broken-link`, when a link does not open. |
| `kit-updates.yml` | Mondays, and each pull request that edits the check | On Mondays, opens one issue, with the label `kit-updates`, when the kit or the skills library changes, or when the tracked copy no longer matches its original. On a pull request, it only writes a summary. |

- The workflows follow the kit's `main` branch, because the kit has no version tags yet. A change to the kit's shared workflows applies here on the next run, with no pull request.
- The changelog job needs the repo setting "Allow GitHub Actions to create and approve pull requests".
- The kit's build checks and agent-readiness check are not here, because the kit does not support Mintlify there yet.

## Copies of kit files

Do not edit these files here. Change the original in the kit, then copy it again.

| Copy in this repo | Original in the kit |
|---|---|
| `.github/workflows/release-notes.yml` | `template/.github/workflows/release-notes.yml` |
| `.github/release.yml`, `.github/pull_request_template.md` | `template/.github/` |
| `lychee.toml` | `template/lychee.toml` |

The weekly check compares the first file with its original. It also reports any change in the kit's `template/` folder, which covers the other files. To handle a report, follow `checks/kit-updates/README.md`.

## Changelog

- Do not add lines to `CHANGELOG.md` in a pull request. The weekly job adds one line for each pull request after the merge.
- In each pull request description, write a `Release note:` line. Use one sentence for readers, or `none` if readers do not need to know.
- The release notes page is off (`enabled: false` in `release-notes.yml`). It comes later, when the API has version numbers.
- The kit's [guide to release notes and changelogs](https://github.com/rrabil/docs-that-work-kit/blob/main/docs/release-notes-how-it-works.md) explains the full system.

## Terminology

- **Tableside API**: the product name.
- **Patron**: a person who orders food. **Staff**: the people who prepare and manage orders.

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

- Write a `title` and a `description` in the frontmatter of every page. `llms.txt` uses them.
- Never put scores or grades in `sample.meta.yml`.
- Add each new file that is not for readers to `.mintignore`. Mintlify publishes Markdown, YAML, and JSON files from the repo unless they are listed there or ignored by default.

## Skills

- To review pages, use the library's `docs-review` skill. To check pages for AI readers, use `ai-readiness`.
- To write a pull request title and description, use `write-pull-request`.
- For Mintlify components and settings, use the `mintlify` skill.

## Commands

- `mint dev` shows a live preview at http://localhost:3000.
- `mint validate` checks the content and the build.
- `mint broken-links` checks the links between pages.
- `node checks/kit-updates/check.mjs` compares this repo with the kit and the skills library.
- `vale sync` downloads the Google style. Run it once before the next command.
- `vale *.mdx api-flows api-reference README.md` checks spelling and style. It is not a required check on pull requests.
