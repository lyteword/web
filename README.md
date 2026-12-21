# The Holy Bible: World English Bible (WEB)

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A clean, searchable Markdown edition of the **World English Bible (WEB)**, a contemporary English public-domain update of the 1901 American Standard Version aligned to the Greek Majority Text New Testament. Providing the complete 66-book Protestant canon (`1,189` chapters, `31,103` verses) from the 2020 stable text edition together with `1,465` translation and textual footnotes, this repository formats every verse cleanly in UTF-8 Markdown with Hugo-compatible YAML front matter for reading, study, software integration, and digital publishing.

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | eBible.org (Michael Paul Johnson, senior editor) |
| **Composition Date** | 2020 (stable text edition; ongoing public-domain update of the 1901 ASV) |
| **Original Language** | Modern American English (updated from 1901 ASV; Greek Majority Text NT) |
| **Edition / Translator** | World English Bible Updated (`engwebp`, 2020 stable text, 66-book canon; Markdown digital edition) |
| **Repository Type** | Primary Text |

## File Structure

The 66 books of the Protestant canon are organized as lowercase hyphenated directories at the repository root (`1,256` Markdown content files excluding `README.md`: `67` `_index.md` files—root plus 66 books—and `1,189` chapter files comprising `1,039` `chapter-<N>.md` files and `150` `psalms/psalm-<N>.md` files):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── genesis/                     # Old Testament (39 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-50.md)
├── ...
├── psalms/                      # 150 Psalms named psalm-<N>.md
│   ├── _index.md
│   ├── psalm-1.md
│   └── ... (psalm-150.md)
├── ...
├── matthew/                     # New Testament (27 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-28.md)
├── ...
└── revelation/
    ├── _index.md
    ├── chapter-1.md
    └── ... (chapter-22.md)
```

## Original Sources

* **Primary Source Edition:** eBible.org, *World English Bible* (2020 edition), archived at [Internet Archive — `world-english-bible-2020`](https://archive.org/details/world-english-bible-2020) (cited in lieu of a historical print edition).
* **Digital Facsimile / Upstream Corpus:** [eBible.org — World English Bible Updated (`engwebp`)](https://ebible.org/details.php?id=engwebp) (combined USFM, VPL/SQL, and plain-text distributions).

## Editorial & Transcription Methodology

* **Digitization Method:** Compiled into structured UTF-8 Markdown from the eBible.org `engwebp` USFM, VPL/SQL, and plain-text distributions (2020 stable text edition, protocanon only). Per the [WEB FAQ](https://ebible.org/eng-web/webfaq.htm#WhatRevision):

  > The World English Bible is an update of the American Standard Version of 1901, which is in the Public Domain. It has been edited to conform to the Greek Majority Text New Testament where there are significant differences in manuscripts. There are some places where the original textual basis decisions made by the ASV translators remain in place, but none of those have any significant effect on meaning. This revision is also in the Public Domain, which sets it apart from other revisions of the American Standard Version, like the New American Standard Bible, the Revised Standard Version, and their descendants. The first pass of the translation was to convert archaic words and word forms to modern equivalents using a custom computer program.
  >
  > Manual editing was then done to add quotation marks (the ASV of 1901 had none), update other punctuation, update usage, and spot check the translation against the original languages in places where the meaning is unclear or significant textual variants exist.

* **Spelling & Punctuation:** Modern American English orthography (e.g., *honor*, *favor*, *labor*, *armor*, *behavior*, *neighbor*, *center*, *color*, *fullness*, *savior*, *scepter*, *judgment*), typographic curly quotation marks and apostrophes (`“`, `”`, `’`), and `Yahweh` (`6,884` occurrences; `LORD` `42` occurrences) for the Tetragrammaton.
* **Pagination & Line Numbers:** No print page numbers are used; Scripture is indexed by book directory, chapter file (`chapter-<N>.md` / `psalm-<N>.md`), and verse number.
* **Omissions & Alterations:** Contains the 66-book Protestant canon only (omitting the Deuterocanon/Apocrypha). Following the Greek Majority Text, the closing doxology of Romans appears at Romans 14:24–26 (with an explanatory footnote at Romans 16:25 noting the Textus Receptus placement).

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `meta`, `year`, `cascade`, `group`, and `listStyle` on `_index.md` files).
* **Reference System:**
  * Each chapter file opens with a level-1 heading (`# <Book> <Chapter>`, e.g., `# Psalm 23`, `# John 1`).
  * Verses are placed one per paragraph and prefixed with **bold Unicode superscript verse numbers** (`**¹**`, `**²**`, ...), e.g. from `psalms/psalm-23.md`:

    ```markdown
    # Psalm 23

    **¹** Yahweh is my shepherd; I shall lack nothing.

    **²** He makes me lie down in green pastures. He leads me beside still waters.
    ```

* **Annotations & Apparatus:**
  * `[^n]` Markdown footnotes appear across `573` chapters (`1,465` total footnote references and matching definitions, `0` mismatches) supplying cross-references, alternate renderings, and textual notes.
  * `*...*` italics appear in `40` chapters (primarily `*Selah.*` in Psalms and Habakkuk 3).
  * One editorial bracket appears (`matthew/chapter-27.md`: `[see Psalms 22:18 and John 19:24]`), and two `&mdash;` HTML entities appear in `psalms/psalm-68.md` (v. 32).
  * No Markdown blockquotes (`>`), raw HTML tags, or hyperlinks are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). The Holy Bible: World English Bible (Digital Edition). GitHub.
https://github.com/lyteword/web
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The World English Bible is in the **Public Domain** (not copyrighted). However, **"World English Bible" is a Trademark of eBible.org**; if you modify the text, you must not use that trademark to identify the altered version.
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
