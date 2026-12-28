# Tableside API docs

This repo holds sample documentation for the Tableside API, a collection of endpoints for building a restaurant ordering and management app. The site is a draft.

[View the live site](https://tableside-api.richardrabil.com)

## What is here

| Path | What it holds |
|---|---|
| `index.mdx`, `quickstart.mdx`, `api-flows/` | The pages |
| `api-reference/` | The OpenAPI file that the API reference pages come from |
| `docs.json` | The site settings and the page order |

For the full list of files and the writing rules, see [AGENTS.md](AGENTS.md).

## Preview the site on your computer

The site is built with [Mintlify](https://mintlify.com).

1. Install the Mintlify command line tool: `npm i -g mint`
2. In the folder that holds `docs.json`, run `mint dev`.
3. Open `http://localhost:3000` in a browser.
