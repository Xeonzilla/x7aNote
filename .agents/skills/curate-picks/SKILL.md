---
name: curate-picks
description: Curate 3 original articles for the homepage "推荐阅读" section (#featured), update front matter and content/_index.md featured metadata, verify the Hugo build, and commit with the standardized curation commit message.
---

# curate-picks

Use this workflow when running a full LLM curation round for the homepage "推荐阅读" (`#featured`) section.

## Product Contract

- Select exactly **3 original posts** with no internal ranking among the final 3 (`featured: true` boolean only; the homepage sorts them by `date` descending).
- Exclude any post with the `repost` tag.
- Exclude the **3 newest posts** by `date` (they already occupy "最近发布").
- Review each candidate's full content, including its curated reader comments under `content/comments/<slug>/*.md` when present.
- Store the curation metadata in `content/_index.md` under the `featured` front matter mapping (`date`, `model`, `note`), which renders as two lines under "推荐阅读": line 1 is `<YYYY-MM-DD>由<model>选读：`, and line 2 is `note`. Do not insert extra spaces between CJK and Latin/digit characters (the site uses `text-autospace`).
- Keep curation commits strictly inside `content/` (modified posts and `content/_index.md`); do not edit `layouts/`, `assets/`, or `hugo.toml`.

## Step 1: Check Site Context and Curation History

Read `content/about.md` first so the chosen theme fits the blog's voice, scope, and comment model, then search prior curation commits:

```powershell
git log --grep="^Curate homepage picks:" --date=short --format="%h %ad %s%n%b---"
```

Review past themes, models, picked slugs, and rationales. You may invent a new theme or intentionally revisit an interesting past theme to offer a different model's perspective. Avoid unintentional repetition with the immediately preceding round unless deliberately revisiting a theme.

## Step 2: Build the Candidate Pool

1. List all articles in `content/posts/*.md` (excluding `_index.md` and any `draft: true` files).
2. Sort all posts by `date` descending (matching Hugo's `.RegularPages.ByDate.Reverse`) and exclude the top **3 newest posts** (which occupy "最近发布").
3. Remove any remaining post whose `tags` include `repost`.
4. Map each candidate `<slug>` to all comment files under `content/comments/<slug>/*.md` (excluding `_index.md`).
5. **Additional article context**: besides body text and comments, pay attention to `lastmod` and in-post update sections (which capture how the author's view evolved over time), and optionally scan internal cross-links (`/<slug>/` backlinks across `content/posts/`) to spot posts that anchor recurring threads. Note that post images are hosted remotely—reading Markdown exposes `cover: true` and image `alt`/title descriptions rather than rendered visuals, so do not claim visual inspection unless a theme specifically requires checking visuals on shortlisted finalists.

## Step 3: Define Theme, Rubric, and Balance

1. Choose a clear, engaging curation theme for this round.
2. Define 3–4 theme-specific evaluation criteria with concrete high/mid/low anchors.
3. **Balance guidance**: value insight, sincerity, unique perspective, readability, and meaningful reader discussion in comments. Do **not** penalize earlier posts solely for rougher polish, looser structure, or shorter length, and consider balance across topics and writing periods alongside theme fit rather than applying a rigid age-bonus formula.
4. If the theme naturally targets a subset of the blog (for example, site engineering or a specific medium), you may pre-filter candidates by tags and titles. **Keep in mind that tags are not guaranteed to be complete or strictly accurate**—some posts are untagged and others cross topic boundaries not captured by their tags—so pre-filter conservatively, always inspect untagged posts and borderline titles, and read full text for anything plausible. For blog-wide themes, evaluate the entire candidate pool.

## Step 4: Two-Stage Funnel Evaluation

Avoid dumping the entire corpus into a single context pass (causes calibration drift and position bias).

### Stage 1 — Batched Screening (Map)

- Partition candidates (each post paired with its comments) into batches of **8–10 posts** (~25k–35k tokens per batch).
- When the environment supports subagents, run batches in parallel (moderating concurrency to ~4–5 batches per wave). Otherwise process batches sequentially and record structured notes after each batch.
- Score every candidate against the shared rubric. Nominate up to **2 candidates** per batch and record one sentence of evidence for each nomination.

### Stage 2 — Finalist Comparison (Reduce)

- Use all nominees when there are **20 or fewer**. For a larger pool, compare the evidence across batches against the shared rubric and shortlist up to **20**.
- Read every finalist in full, including their comments.
- Do not rely blindly on raw Stage 1 scores across batches. Compare finalists directly (or pairwise) for theme fit, depth, voice, comment resonance, and overall balance. When relevant to the theme (for example, how a piece matured over time), you may also check `git log -p content/posts/<slug>.md` for shortlisted finalists.
- Select the final **3 posts**.

## Step 5: Write `featured` Metadata and Update Content Files

1. Prepare the `featured` mapping for `content/_index.md`:
   - `date`: full review date in `YYYY-MM-DD` (unquoted YAML date, e.g. `2026-12-11`)
   - `model`: exact reviewing model version string (e.g. `"Claude Opus 4.6"`)
   - `note`: **one concise, natural plain-text Chinese sentence** summarizing the theme (no Markdown or HTML markup, and **no extra spaces between CJK and Latin/digit characters** because the site enables `text-autospace`).

   The homepage renders these as two lines: first `<YYYY-MM-DD>由<model>选读：` (e.g. `2026-12-11由Claude Opus 4.6选读：`), then `note` on the second line.

2. Find and remove `featured: true` from all previously featured posts:

```powershell
git grep -l "^featured:" content/posts
```

3. Add `featured: true` to the front matter of the 3 newly selected posts.
4. Set the `featured` mapping (`date`, `model`, `note`) in `content/_index.md` front matter.

## Step 6: Format, Verify, and Commit

1. Format only the modified Markdown files with `oxfmt` (never run `oxfmt` on `layouts/` or `archetypes/`):

```powershell
oxfmt content/_index.md content/posts/<changed-1>.md ...
```

2. Run the canonical production Hugo build:

```powershell
hugo --environment production --cleanDestinationDir --panicOnWarning --printI18nWarnings --printPathWarnings --printUnusedTemplates --minify --gc
```

The build enforces that `featured` on posts is a boolean, no `repost` post is featured, exactly 3 posts are featured, none overlaps the 3 latest posts, and `content/_index.md` has valid `featured.date`, `featured.model`, and `featured.note`.

3. Inspect `public/index.html` and `public/index.md` to confirm "推荐阅读" displays the two description lines (`<YYYY-MM-DD>由<model>选读：` and `note`) and the 3 selected posts between "最近发布" and "最近更新".
4. Only after formatting and build verification succeed (unless the user explicitly asked to preview before committing), stage **only** the curation files (`content/_index.md` and modified posts) and commit with the standardized format:

```powershell
git commit -m @'
Curate homepage picks: <brief theme>

Model: <exact reviewing model version>
Theme: <exact featured.note>
Picks:
- <slug-1> — <brief rationale>
- <slug-2> — <brief rationale>
- <slug-3> — <brief rationale>
'@
```
