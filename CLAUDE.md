# Synqmatic

Personal blog of technology explorations. Static site for GitHub Pages (custom domain in `CNAME`): plain HTML, one stylesheet (`css/styles.css`), one script (`js/site.js`). No build step, no dependencies, no test suite.

## Structure

Three sections, each split into sub-sections. Every folder below is a page at `<folder>/index.html`.

- `ai/`: `overview/`, `fde/` (process articles are linked from the loop, general posts go in the post list), `data-center-architecture/` (has `gpu-architecture/`, `memory-hierarchy/`, `interconnects-networking/`, `storage-systems/`)
- `programming/`: `python/`
- `cloud/`: `aws/` (has `s3/`), `azure/`, `gcp/` (has `cloud-build/`, `gke/`, `ncc/`), `oci/` (has `iam/`), `aviatrix/` (has `edge/`, `bgp-over-lan/`, `controller/`)

**Posts live only on the final page of a category.** A page with child pages is a hub: it lists its sub-sections, never posts.

## Adding a post

1. Copy `post-template.html` into the sub-section's folder (e.g. `ai/overview/posts/`). Match tone and structure of `ai/overview/posts/how-clouds-host-claude.html`.
2. Fix the relative paths for the new depth (css, js, home, crumbs, back link).
3. Fill the crumbs (`Synqmatic / Section / Sub-section / Title`) and the `Section` meta field (e.g. `AI / AI Overview`). Remove all placeholders, prompts and unused optional sections.
4. Add an entry to that sub-section's `index.html`, newest first, copying an existing entry's markup.

## Conventions

- Head, header, nav and footer are copy-pasted on every page. A change to any of them must be applied to every page.
- Section pages carry two nav rows: `tracknav` (AI, Programming, Cloud) and `tracknav subnav` (siblings). Use `aria-current="page"` for the current page and `"true"` for its ancestors.
- Use `git mv` for moves, and rewrite every relative link the move affects.

## Working principles

- **Think first.** State assumptions. If a request has more than one reading, or something is unclear, ask before building.
- **Keep it simple.** Smallest change that works. No speculative features, abstractions or options.
- **Stay surgical.** Touch only what the task needs. Mention unrelated problems instead of fixing them. Clean up only what your own change orphaned.
- **Verify.** Define how you'll know it worked, then check. After any edit, confirm every `href`/`src` in the changed pages resolves to a real file. For layout changes, look at the page rendered.

Do not commit unless asked.
