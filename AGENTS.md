# AGENTS.md

Guidance for coding agents working in this repository.

## What this is

neuronhub (https://neuronhub.org) is a neuroscience blog. Gatsby 2 site with `@narative/gatsby-theme-novela`, hosted on Netlify, edited through Netlify CMS at `/admin`.

The site is live and in use. Juan García Ruiz (GitHub `juan-garciaruiz`) publishes articles and interviews through the CMS. Jesús Copado (`jesuscopado`) owns the repo and the Netlify site.

## Rules

- **Never archive this repo or make it read-only.** Netlify CMS commits to it through Git Gateway. When the repo was archived (July to October 2026), editors could not publish.
- Do not push to `master` without asking. Every push to `master` deploys to production.
- Do not rename or move existing post folders. The URL comes from the post title, but images and cross-language links depend on the folders.
- Do not touch `cms/posts/*` branches. They are drafts from the CMS editorial workflow.
- Do not upgrade Gatsby, the theme or React as a side task. The stack is from 2020 and a major upgrade is a project of its own.

## Content

- One folder per post: `content/posts/YYYY-MM-DD-slug/index.md`, images in `images/` next to it.
- Frontmatter fields (match `static/admin/config.yml`): `title`, `author`, `date` (`YYYY-MM-DD`), `excerpt` (optional), `hero` (relative path, e.g. `images/foo.jpeg`).
- `author` must match a `name` in `content/authors/authors.yml`.
- Posts are written in Spanish, some also in English or French. Each translation is its own post. They link to each other with a `<span class="clarification-box">` at the top of the body.
- Posts can use `collapsible` sections. The click logic is in `static/collapse_section.js`. The styles for both classes are in `src/@narative/gatsby-theme-novela/components/MDX/MDX.tsx`.
- Do not edit post prose unless asked. The author writes it.

## Code

- Theme customizations use Gatsby shadowing: files in `src/@narative/gatsby-theme-novela/` replace the files with the same path in the theme package. To change a theme component, copy it there and edit the copy.
- Colors and fonts: `src/gatsby-plugin-theme-ui/index.ts`.
- Site metadata, Mailchimp, Google Analytics, sitemap and robots: `gatsby-config.js`.
- CMS config: `static/admin/config.yml`. Backend is `git-gateway` with `publish_mode: editorial_workflow`.

## Running

- No npm scripts. Use `npx gatsby develop` and `npx gatsby build`.
- Needs an old Node (12 or 14). Modern Node versions are not expected to build Gatsby 2.
- Netlify build settings are in the Netlify dashboard, not in the repo (there is no `netlify.toml`).

## Users and login

`/admin` login uses Netlify Identity (email + password, or GitHub). Sign-ups are closed. Users are managed in the Netlify dashboard, not in this repo.
