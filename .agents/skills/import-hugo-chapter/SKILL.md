---
name: import-hugo-chapter
description: Import a Word manuscript and its photos into this Hugo history site, including letter transcriptions, editorial notes, navigation, footnotes and local preview.
---

Check git status and inspect sibling _index.md files for front matter and navigation order. Use content/03-argentinien/peter-mueller as an example. Choose a short ASCII folder name, set title, navTitle and weight, and use a publication date only when known.

Convert in a temporary directory with `pandoc "$absolute_docx" --wrap=none --extract-media=. -o raw.md`. Keep the original conversion for comparison. Copy referenced media into the chapter's images/ directory with stable filenames. Inspect sizes and pixel dimensions before reducing oversized scans. Keep small originals and check legibility.

- Preserve historical spelling and remove the duplicate manuscript title. Inspect all editorial notes, including variants of “Für Zeno” and “an Zeno”. Resolve internal links with Hugo relref using the actual content path.
- Word may use the same bold, escaped <brief> marker at both ends. Check boundaries in context and pair them as `{{% letter %}}` and `{{% /letter %}}` on separate lines with blank lines around the text.
- Use `{{< figure src="./images/example.jpg" caption="…" >}}`. Read adjacent paragraphs for split or shared captions. Discard automatic Word descriptions. Leave narrative prose outside figures. For pairs wrap two shortcodes in a div with inline `display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:1rem` and blank lines around each shortcode. Place shared captions below the pair.
- Check footnote references against definitions in reading order. Inspect Pandoc underline spans, superscripts, escaped punctuation, orphan backslashes, malformed emphasis and unexpected Unicode. Preserve meaningful line breaks and editorial brackets.

Build with `hugo --destination "$temporary_directory/public"` to avoid rewriting docs/. Inspect rendered HTML for literal Markdown, correct sidebar order, letter and figure counts, working media paths, internal links and matching footnote targets. The public URL may omit numeric section prefixes. For review run `hugo server --renderToMemory` and share the local chapter URL.
