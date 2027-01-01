# x7aNote

> Hugo-based static personal blog.

## Scope And Product

- These instructions apply to the whole repository unless a nested `AGENTS.md` overrides them. `CLAUDE.md` points here; keep shared guidance in this file.
- Treat the repository as one author's publishing system, not a reusable Hugo theme. Optimize for the current author and readers, not hypothetical users, plugins, browsers, or deployment targets.
- The product includes HTML pages, tags, curated static comments, no-JS message submission, Atom and sitemap discovery, Markdown alternates for the home, about, and article pages, `llms.txt`, generated Open Graph images, accessible responsive presentation, and controlled remote image publication.
- Keep the site static-first and Hugo-native. Do not add frontend JavaScript unless explicitly requested; the deployed CSP uses `script-src 'none'`.
- Treat the declared browser baseline as a guarantee that core content, navigation, and interactions work, not that every decorative effect is identical. Adopt optional CSS enhancements early when they degrade naturally; require stable Chromium, Firefox, and Safari support for core interactions. Raise minimum versions only for a concrete reader benefit that cannot degrade cleanly, not on a mechanical schedule.
- Preserve stable public URLs, readable content, accessibility, media privacy, and correct output across every published format.
- Keep one source of truth for each publishing rule. Repeating a native property lookup is fine; deciding independently in several templates what counts as a repost is not. Avoid forwarding wrappers, parallel data models, feature switches without a real choice, and compatibility code for hypothetical needs.
- Add build-time rejection only for plausible workflow mistakes that could silently publish broken relationships or security, privacy, or accessibility defects and that have a specific fix. Accept or normalize harmless differences; rely on Hugo, omission, or preview for stable internal constants and hypothetical states.
- Treat scripts, tests, external services, remote build dependencies, alternate formats, and deployment hooks as maintenance costs. Keep them only for recurring workflows or current author/reader value.
- When removing a product concept, remove its metadata, archetypes, configuration, validation, documentation, and compatibility code in the same change.

## Hugo Project Structure

- Use Hugo's current template system directly. Keep site-wide lookup templates at `layouts/`, put real content-type differences under `layouts/<type>/`, and encode kind and output format in filenames, as in `home.feed.xml`, `posts/page.html`, `posts/page.markdown.md`, and `tags/term.html`. Do not reintroduce legacy `_default`, `partials`, or `shortcodes` paths or compatibility wrappers.
- Let Hugo's lookup rules select distinct page domains instead of dispatching them from a catch-all template with `.Section`, `.Type`, or `.Kind` branches. Keep a generic fallback only for current generic pages, and add a type directory only when that type has distinct current behavior.
- Reserve `layouts/_markup/`, `layouts/_shortcodes/`, and `layouts/_partials/` for their Hugo-defined roles. Add adjacent output-specific hook or shortcode variants only when correctness requires distinct rendering; otherwise prefer a compatible fallback, especially for bounded outputs where a specialized template may have no current consumer. Do not post-process rendered content. Organize partials by coherent domain or pipeline rather than a generic component hierarchy; keep short one-off markup inline.
- Keep each output template readable on its own. Extract a partial for a shared rule or output fragment, a coherent processing step, or a replaceable external service. Prefer a little repeated markup to a shared template with switches for each caller.
- Use `Page.Render` only when the rendered page's type should select the view. Give each implementation the same name under `layouts/<type>/_views/`, as in `.Page.Render "_views/compact-list-item" .`.
- Pass native Hugo objects directly. Use a small `dict` when a caller must supply additional context or a partial returns several related results. Keep format-specific decisions with the consumer; a display date and an Atom activity timestamp have different contracts.
- Prefer explicit inputs and render scopes over mutable `Page.Store` flags. When a consumer needs values collected by render hooks or shortcodes, establish the rendering dependency at the read site. Keep `{{ $noop := .Content }}` before reading gallery and image data in the post's `head-extra`. Reserve `templates.Defer` for dependencies that require the full site to finish rendering.
- Put resources that Hugo transforms, fingerprints, or publishes in `assets/`; put byte-for-byte public files in `static/`. Do not duplicate a resource across both ownership models.
- Keep configuration in the single `hugo.toml` while it remains cohesive. Split configuration only for a real environment or independently maintained domain, not to imitate a reusable theme or a larger project.
- Never commit `params.remote_images.fetch_header_value`; it is the secret the image origin checks. Locally it lives in the gitignored `config/_default/params.toml` (`[remote_images]` with `fetch_header_value`), which Hugo merges into `hugo.toml`; Vercel sets `HUGOxPARAMSxREMOTE_IMAGESxFETCH_HEADER_VALUE`. Keep only that value there, and copy the file into new worktrees because Git does not. Rotate by updating the Cloudflare rule before the value: Hugo caches failed fetches under the header-derived key.

## Content And Output Contracts

- Do not edit generated output or caches: `public/` or `.vercel/cache/`. Hugo file caches live in the shared cache dir (`HUGO_CACHEDIR`), not in the repository.
- Use tags only. Post tag values are lowercase `kebab-case` slugs, and every used tag has `content/tags/<slug>/_index.md`; the term page title owns public display casing. Order tags by meaning, with broad subject first and writing-nature tags last.
- Public responses are “评论”; submission entry points are “留言”. Comments live at `content/comments/<post-slug>/<nn>.md`, use continuous two-digit numbering, and do not support images.
- Post activity reflects publication and edits to the post itself (`lastmod`, otherwise `date`). Adding or editing comments does not change post timestamps, homepage ordering, Atom updates, or sitemap `<lastmod>`.
- Atom includes only original posts, ordered by post activity. Keep `<published>` at `date`, entry `<updated>` at post activity, and feed `<updated>` at the newest emitted activity.
- HTML pages use trailing slashes; file outputs keep extensions. Internal Markdown links use current root-relative canonical paths, optionally with a fragment, or bare fragments; paths must resolve, while fragments are not validated. Absolute URLs to this site and page-relative links are unsupported.
- Markdown alternates exist for the home, about, and article pages. Append `index.md` to the canonical path (`/index.md`, `/about/index.md`, `/<post-slug>/index.md`). For the about page and articles, `/<slug>.md` redirects to `/<slug>/index.md`. Shared front matter comes from `layouts/_partials/markdown/front-matter.html`. The home alternate is a generated article index.
- Vercel serves the same Markdown on canonical GET and HEAD requests with `text/markdown` first in `Accept` at full weight. Keep `Vary: Accept` on both representations and apply Markdown `noindex` only to direct `index.md` URLs. Keep the top-level HTML-only exclusions (`tags`, `message-sent`) in sync across negotiation and the Markdown redirect in `vercel.json`.
- Markdown image sources are relative paths resolved through `params.remote_images.base_url`. Reject absolute URLs, query strings, fragments, traversal, or missing dimensions; publish fetched images using Hugo's canonical media-type suffix.
- Publish remote images under `/images/` with hashed filenames. Public output must not expose source object paths, article slugs, or source filenames.
- Keep `image/avif` and `application/octet-stream` trusted in `security.http.mediaTypes`; they are required for controlled AVIF images and remote Open Graph fonts.
- Empty alt text is allowed for post cover images; informative article images need meaningful alt text.
- For an equal-height image row, write a `> [!gallery]` callout with one Markdown image per unordered list item (`> - ![alt](01.avif "caption")`).
- Open Graph images are generated PNGs. Keep article titles complete and on one line; do not shrink below the current minimum font size without recalibrating boundary images.
- When changing Open Graph fonts, update the pinned URLs and `security.http.urls` together. Regenerate `data/open_graph/title_widths.json` from the Medium font's `hmtx` advance widths for U+0020 through U+007E in thousandths of an em. Check the 25-character CJK boundary and mixed-case Latin titles against the rendered PNGs.
- Update `static/llms.txt` when changing the site title, author, base URL, Feed or sitemap paths, or Markdown URL policy.
- Keep `static/.well-known/ai-catalog.json` in sync with the site title, base URL, and the URLs and media types of the reading guide, Markdown article index, and Atom feed. Keep each resource's ARD identifier stable across URL changes on the same domain.

## Implementation

- Follow Hugo's naming for built-ins. Use `snake_case` for project `params`, lower camel case for template locals, and `kebab-case` for CSS classes, shortcodes, assets, and public URL segments.
- Write CSS with logical properties and axis shorthands (`margin-block`, `inline-size`, `text-align: end`). Keep physical forms only for bare zero resets and where no logical equivalent exists or the physical meaning is the intent: media queries, viewport units, transforms, and the visually-hidden clip pattern.
- Maintenance is primarily LLM-driven, so prefer locally explicit code over names or indirection whose only benefit is readability. Do not introduce a local variable, alias, helper definition, or named intermediate merely to shorten repeated syntax or narrate a straightforward expression; keep it inline unless the name preserves context across scopes, stores a transformed or non-trivial result, carries state, or represents a real domain boundary.
- Preserve the existing `article-grid`, `compact-list-grid`, `compact-list`, and `compact-list-columns.html` ownership patterns when editing those layouts.
- Follow the latest stable Hugo release. Keep the deployment version check non-blocking and the local and Vercel versions aligned.
- `.claude/skills/` points to `.agents/skills/`; modify only `.agents/skills/`. Put reusable workflows in skills rather than expanding this file.
- When moving, renaming, adding, or removing files and paths described by a project skill, update that skill's instructions and examples in the same change and search `.agents/skills/` for stale references.

## Verification

- Run required formatters before builds and report meaningful verification in the final response.
- After changing templates under `layouts/`, run `gotmplfmt -w layouts`. Also pass each changed template ending in `.markdown` or `.md` explicitly because directory scanning does not find them.
- After changing supported Markdown, JSON, TOML, or CSS files, run `oxfmt` only on the changed files. Do not use it for Hugo templates or archetypes.
- After output-affecting changes, run:

```powershell
hugo --environment production --cleanDestinationDir --panicOnWarning --printI18nWarnings --printPathWarnings --printUnusedTemplates --minify --gc
```

- For a full content sweep, add `--buildDrafts --buildFuture --buildExpired` to the production command.
- To verify remote resources, replace `--gc` with `--ignoreCache`. For release checks, also include the full content sweep flags. `--ignoreCache` bypasses existing files without refreshing them, and combining it with `--gc` can evict them.
- Start with the first `ERROR` in the build log. In diagnostics from `fail.html`, `Fix` suggests a correction and `Source` identifies the calling template. Since Hugo v0.173.0, `errorf` stops the current template execution. Rebuild after each fix to catch later errors on the same path.
- An interrupted render can leave templates unused. If an unused-template panic obscures the cause, rerun without `--panicOnWarning` to see the full error trace. Verify the fix with the strict command above.
- Documentation, agent guidance, deployment metadata, and other non-output changes do not require a Hugo build; use targeted validation instead.
- A successful build is only the baseline. Inspect representative HTML, XML, Markdown, headers, images, links, or redirects when the changed contract needs it. Use temporary fixtures for relevant positive, negative, and boundary cases, then remove them.

## Completion

- Preserve unrelated user changes and never edit generated output directly.
- For a coherent completed change, suggest a brief English commit message that starts with a capital letter and is not Conventional Commits unless requested.
