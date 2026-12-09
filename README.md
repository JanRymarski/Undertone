# Undertone

Undertone: I paint in oil to full albums and track every session to find out what the music does to my hand. Devine passion project, 2026.

The project was called Backseat until 9 December 2026; older diary posts still use that name.

This repo holds the development diary (built with [Astro](https://astro.build)), published at https://janrymarski.github.io/Undertone/

## Writing a diary post

```sh
npm install
npm run new -- "Day 2: Audio analysis research"   # creates a post from the template
npm run dev                                        # preview at http://localhost:4321/Undertone/
```

Posts live in `src/content/posts/`. The research question page is `src/pages/research.astro`.
Pushing to `main` rebuilds and deploys the site through GitHub Actions.

## Style

Light monospace look: Fragment Mono, pill links, thin rules, no images.
