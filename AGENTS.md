# Genkit Docsite Guide

Read `DOCUMENTATION-GUIDANCE.md` before authoring or restructuring documentation pages.

## Authoring Docs

- Author unified source docs in `src/content/docs/docs/**/*.mdx` using `supportedLanguages` frontmatter, `<Lang>` blocks for language-specific differences, and neutral `/docs/<slug>/` internal links.
- Never hand-edit generated, gitignored build artifacts: `src/content/docs/docs/{js,go,dart,python}/`, `public/llms*.txt`, `public/_llms-txt/`, `.astro/`, or `dist/`.
- When adding, renaming, or changing `supportedLanguages` on a docs page, update `src/sidebar.ts` as needed and run `pnpm sync-firebase-docs-redirects` so `firebase.json` redirects stay in sync.

## Package Manager, Formatting & Verification

- Use `pnpm` only (never `npm` or `yarn`).
- Format touched `.mdx` files with `pnpm exec tsx src/scripts/format-docs.ts <mdx-files>` and `pnpm format:casing <mdx-files>` (both apply only to `.mdx` files).
- Run `pnpm exec prettier --write <mdx-files>` on touched `.mdx` files only (do not run Prettier on `src/sidebar.ts`, which uses double quotes).
- Verify changes with `pnpm build` (generates language pages, checks `firebase.json` redirects, builds bundles and `llms*.txt`, and runs `astro build`).

## Commit & PR Titles

- Use `docs: <summary>` or `docs(<section>): <summary>`.
