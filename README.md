# neuronhub

Neuroscience blog in plain language: https://neuronhub.org

> A veces el lenguaje científico puede resultar incomprensible. El objetivo de neuronhub es muy simple: entretenerte un poco y que aprendas algo mientras te tomas un café.

Articles and interviews with researchers, written by Juan García Ruiz. Most posts are in Spanish, some are also in English or French.

## How it works

- **Site**: [Gatsby 2](https://www.gatsbyjs.com/) with the [Novela theme](https://github.com/narative/gatsby-theme-novela).
- **Hosting**: Netlify. Every push to `master` triggers a new deploy.
- **Editor**: Netlify CMS at https://neuronhub.org/admin
- **Login**: Netlify Identity, invite only.

## Publishing a post

1. Go to https://neuronhub.org/admin and log in.
2. Create a new post: title, author, date, hero image and body.
3. Save it. The CMS opens a pull request on a `cms/posts/...` branch (editorial workflow).
4. Set the status to **Ready** and click **Publish**. The CMS merges the pull request into `master`.
5. Netlify builds the site. The post is live in a few minutes.

## Users

Users are managed in the Netlify dashboard, under the site's **Identity** section. Sign-ups are closed, so a new editor needs an invite.

To change an editor's email: invite the new email, check that the login works, then delete the old user. Posts live in Git, so deleting a user does not delete any content.

## Repository layout

```
content/posts/<YYYY-MM-DD-slug>/index.md   # one folder per post
content/posts/<YYYY-MM-DD-slug>/images/    # post images
content/authors/authors.yml                # author bios and avatars
static/admin/config.yml                    # Netlify CMS config
src/@narative/gatsby-theme-novela/         # theme overrides (shadowing)
src/gatsby-plugin-theme-ui/                # colors and fonts
gatsby-config.js                           # site metadata and plugins
```

## Running locally

There are no npm scripts in `package.json`. The Netlify build settings live in the Netlify dashboard. This is a 2020 Gatsby 2 project, so it needs an old Node version (Node 12 or 14).

```
yarn install
npx gatsby develop
```

To edit content locally through the CMS, run `npx netlify-cms-proxy-server` next to `gatsby develop`, then open http://localhost:8000/admin (`local_backend` is on).

## Important

Do not archive this repository. The CMS writes to it, so an archived repo breaks `/admin`.
