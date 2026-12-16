# Learn Git

A website for learning Git in Indonesian. Each chapter provides a concise explanation, Git commands you can run yourself together with their expected output, and a summary.

Built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build). The site is published at https://ko-learn.github.io/learn-git/.

## Running locally

```bash
npm install
npm run dev             # http://localhost:4321/learn-git/
npm run build           # output in dist/
npm run preview
npm run check:examples  # runs the examples in the lessons and compares their output
```

`check:examples` requires Git and Bash (Git Bash on Windows).

## Content structure

The lessons are located in `src/content/docs/`, with one folder per section:

| Folder | Topics |
|---|---|
| `getting-started/` | Introduction to Git, Installation and Configuration, Your First Repo |
| `basics/` | Staging and Committing, Reading History, .gitignore, Undoing Changes, Reading Diffs |
| `branch/` | Branches, Merge, Resolving Conflicts, Rebase, Cherry-pick |
| `remote/` | Remotes, Fetch and Pull, Collaboration and Pull Requests |
| `advanced/` | Stash, Reflog, Bisect, Worktree, Tags and Releases |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-git`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://<owner>.github.io/learn-git/`.

If the repository is renamed, update `base` in `astro.config.mjs` accordingly.
