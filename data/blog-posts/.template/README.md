# Writing a blog post

Start with [blog-template.md](blog-template.md). It's a syntax sampler, not a list of sections every post needs. Replace the sample subtitle, date, and other placeholders. Delete unused examples and the sample discussion prompts.

## Where files go

- **Draft:** `data/blog-posts/backlog/<slug>.md`. Keep drafts here until the author approves publication. This keeps them off the site, **not private** in a public repo.
- **Publish:** move the approved file to `data/blog-posts/<slug>.md`. Use a short lowercase, hyphenated filename, e.g. `context-window-2026.md` → `/blog/context-window-2026`. Renaming a published file changes its URL.
- **Authoring notes:** keep them in `.template/`. The [loader](../../../lib/markdown.ts) discovers **every top-level `.md` file**, regardless of date or `featured`. Don't put a README at the post root.
- **Images and downloads:** put files in `public/blog/` and link to `/blog/filename.ext` (no `public` in URLs). Check case and avoid spaces.

## Front matter

Put YAML at the very start of the file. Quote dates as `YYYY-MM-DD` strings, use real booleans, and reuse existing categories and hashtags where practical.

```yaml
---
title: "Where Did Figure 4 Come From?"
subtitle: "On trying to reproduce your own results"
date: "2026-03-17"
author: "Velitchko Filipov"
hashtags:
  - Reproducibility
categories:
  - Tips & Tricks
excerpt: "A reviewer wants to check one number. Which version of the script actually produced it?"
featured: false
---
```

- The [post page](../../../app/blog/%5Bslug%5D/page.tsx) supplies the title (`h1`), optional subtitle, date, author, reading time, hashtags and categories. Don't repeat the title in the body. Omit the `#` in hashtag values. Use `[]` for an empty list, not a blank `-`.
- Give the excerpt a specific point in plain text. Page metadata uses its first 160 characters. `featured` isn't a draft flag.
- Optional fields below go **inside** the YAML, before the closing `---`. `image` sets the social preview, not the body image. The loader also accepts `preview` or `ogImage`, then looks for the first Markdown image or HTML image. Attachments appear below the article.

```yaml
image: "/blog/figure-4.png"
attachments:
  - name: "Reproduction checklist"
    url: "/blog/checklist.pdf"
    type: "pdf"
```

## Voice and structure

If In My Voice is available, use profile `blog`, context `blog/post`, for both short and long pieces. Never commit the profile or its private samples. Otherwise read a nearby post in the same genre: [Dear Reviewer](../dear-reviewer-2025.md) for a letter, [Context Window](../context-window-2026.md) for an argument, or [README.md](../readme-2026.md) for a hands-on guide.

1. Open with the actual problem, observation or claim. Let the reader picture it before explaining the terminology.
2. Use `##` for sections and `###` for subsections. A short reflection may need neither. Leave blank lines around blocks. Use `---` on its own with blank lines around it for a change of scene or argument.
3. Keep the author's asides, doubts and dry humor where they serve the point. Explain the trade-off a skeptical reader might raise. Let a short observation stand alone after a longer explanation.
4. Close with the consequence, a callback or a question someone can actually answer. A discussion section is optional. Don't manufacture an anecdote, a quote, a reference or a punchline.

## Formatting choices

| Syntax | Use it for |
| --- | --- |
| `<mark>what changed</mark>` | The phrase a skimming reader should remember. Highlight sparingly, not whole paragraphs. |
| `**bold**` | A key distinction, a warning or a scannable step label. |
| `*italics*` | An aside, an imagined thought or emphasis you'd hear when speaking. |
| `~~old wording~~` | A visible correction when readers need the history. |
| `` `package-lock.json` `` | Literal code, filenames, flags and short commands. |
| `[descriptive text](/blog/context-window-2026)` | Related posts, documentation and sources. Link the relevant words. |
| `![What the figure shows](/blog/figure-4.png)` | A body image. Write useful alt text and explain the takeaway nearby. |

A single newline usually flows into the same paragraph. Use a blank line for a new paragraph or `<br />` for an intentional line break. Raw HTML passes through without sanitization. Use only trusted markup; never paste scripts, event handlers or third-party embeds. Inside block HTML, use HTML tags rather than relying on Markdown parsing.

### Quotes and callouts

Use `>` for a passage worth setting apart. Attribute real quotations and preserve their wording. Clearly introduce hypothetical dialogue as hypothetical. For your own warning or takeaway, label it rather than implying somebody said it. The site styles ordinary blockquotes; don't rely on GitHub-specific `[!NOTE]` syntax.

```markdown
> **Before deleting the account:** Check whether it's your only way to sign in to another service.

> First paragraph of a quotation.
>
> Second paragraph of the same quotation.
```

Use a short `<mark>` inline if breaking the paragraph would interrupt the argument. Reserve a standalone callout for something the reader should pause over before continuing.

### Lists, checklists and tables

Use bullets for alternatives, numbered lists for ordered steps, and `- [ ]` or `- [x]` for actions readers can track. Checkboxes are interactive; the browser saves their state by post slug and checkbox position, so reordering published tasks can misalign saved progress.

Use a GFM table when readers should compare the same properties across several options. Include a header and separator row, escape literal pipes as `\|`, and keep cells short. Tables scroll horizontally on narrow screens. Put longer qualifications in prose.

```markdown
| Artifact | What to check |
| --- | --- |
| Script | Can I run it from a fresh clone? |
| Figure | Does it match the published result? |
```

### Code and math

Use one language identifier after the opening fence. The pipe-separated line in the template lists alternatives; **don't copy it literally**. The blog explicitly configures `bash`, `python`, `typescript`, `markdown`, `dockerfile`, `latex` and `bibtex` (using the LaTeX grammar). For plain output or an unsupported language, omit the identifier. Code blocks get a copy button, so omit shell prompts and keep output separate from commands.

````markdown
```bash
python scripts/figure4.py --output figures/figure4.pdf
```
````

Use four backticks around a Markdown example containing triple-backtick fences. A `latex` fence shows source. The pipeline parses `$...$` and `$$...$$` math but doesn't run a KaTeX typesetting plugin. Preview equations rather than assuming they'll be typeset.

### Citations and references

Place `<sup>[1](#note-1)</sup>` next to the supported claim. Match each number to a unique `id` in the reference list, reuse it for repeat citations, and verify the source actually supports the claim. Use the template's HTML structure:

```html
<ol>
  <li id="note-1">
    <strong>Work title</strong><br />
    Author(s), year, venue.<br />
    <a href="https://example.org/" target="_blank" rel="noopener noreferrer">Source</a><br />
    Extended: Explain the specific result or argument this post uses.
  </li>
</ol>
```

Put the list under `## Notes & References`. Omit that section if there are no references.

## Before opening a PR

- Check the diff for placeholders, broken anchors, accidental changes to numbers, citations, code or front matter, and private material. Run `git diff --check`.
- Run `npm run dev` and inspect `/blog` and `/blog/<slug>` on narrow and wide screens, in both themes. For a draft, preview a temporary top-level copy locally and remove the copy before staging. Check images, tables, copy buttons, checklists and reference jumps.
- Run `npm run build` when possible. Check that the post is listed only if intended. Keep each post's changes and its assets together in one PR; keep authoring docs separate.
