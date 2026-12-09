# Semantic Line Breaks

## Summary

When writing text with a compatible markup language,
add a line break after each substantial unit of thought.

## Introduction

_Semantic Line Breaks_ describe a set of conventions
for using insensitive vertical whitespace
to structure prose along semantic boundaries.

Many lightweight markup languages,
including
[Markdown][markdown],
[reStructuredText][restructuredtext], and
[AsciiDoc][asciidoc],
join consecutive lines with a space.
Conventional markup languages like HTML and XML
exhibit a similar behavior in particular contexts.
This behavior allows line breaks to be used as semantic delimiters,
making prose easier to author, edit, and read in source ---
without affecting the rendered output.

To understand the benefit of semantic line breaks,
consider the following paragraph from the
[_Universal Declaration of Human Rights_][udhr]:

> All human beings are born free and equal in dignity and rights. They are endowed with reason and conscience and should act towards one another in a spirit of brotherhood.

Without any line breaks at all,
this paragraph appears in source as a long, continuous line of text
(which may be automatically wrapped at a fixed column length,
depending on your editor settings):

<pre>
All human beings are born free and equal in dignity and rights. They are endowed with reason and conscience and should act towards one another in a spirit of brotherhood.
</pre>

Adding a line break after each sentence
makes it easier to understand the shape and structure of the source text:

<pre>
All human beings are born free and equal in dignity and rights.
They are endowed with reason and conscience and should act towards one another in a spirit of brotherhood.
</pre>

We can further clarify the source text by adding a line break
after the clause "with reason and conscience".
This helps to distinguish between
the "and" used as a coordinating conjunction between "reason and conscience" and
the "and" used as a subordinating conjunction with the clause
"and should act towards one another in a spirit of brotherhood":

<pre>
All human beings are born free and equal in dignity and rights.
They are endowed with reason and conscience
and should act towards one another in a spirit of brotherhood.
</pre>

Despite these changes made to the source,
the final rendered output remains the same:

> All human beings are born free and equal in dignity and rights.
> They are endowed with reason and conscience
> and should act towards one another in a spirit of brotherhood.

By inserting line breaks at semantic boundaries,
writers, editors, and other collaborators
can make source text easier to work with,
without affecting how it's seen by readers.

## Semantic Line Breaks Specification (SemBr)

The key words "MUST", "MUST NOT", "REQUIRED",
"SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
"RECOMMENDED", "MAY", and "OPTIONAL"
in this document are to be interpreted as described in
[RFC 2119][rfc2119].

1. Text written as plain text or a compatible markup language
   MAY use semantic line breaks.
2. A semantic line break
   MUST NOT alter the final rendered output of the document.
3. A semantic line break
   SHOULD NOT alter the intended meaning of the text.
4. A semantic line break
   MUST occur after a sentence,
   as punctuated by a period (.),
   exclamation mark (!), or
   question mark (?).
5. A semantic line break
   SHOULD occur after an independent clause
   as punctuated by a comma (,),
   semicolon (;),
   colon (:),
   or em dash (—).
6. A semantic line break
   MAY occur after a dependent clause
   in order to clarify grammatical structure or satisfy line length constraints.
7. A semantic line break
   is RECOMMENDED before an enumerated or itemized list.
8. A semantic line break
   MAY be used after one or more items in a list
   in order to logically group related items or satisfy line length constraints.
9. A semantic line break
   MUST NOT occur within a hyphenated word.
10. A semantic line break
    MAY occur before and after a hyperlink.
11. A semantic line break
    MAY occur before inline markup.
12. A maximum line length of 80 characters is RECOMMENDED.
13. A line MAY exceed the maximum line length if necessary,
    such as to accommodate hyperlinks, code elements, or other markup.

## Why Use Semantic Line Breaks?

For a **writer**,
semantic line breaks allow the physical structure of text
to reflect the logical structure of the thoughts that produce them.

For an **editor**,
semantic line breaks make it easier to identify grammatical mistakes
and find opportunities to simplify and clarify without altering original intent.

For a **collaborator**,
semantic line breaks keep version control history focused:
a change to one sentence or clause shows up as a change to one line,
rather than as a reflow of the entire paragraph.

For a **reader**,
semantic line breaks are entirely invisible —
no changes to the source text appear in the final rendered output.

## FAQ

### Which light markup languages support semantic line breaks?

The following light markup languages
are verified to support semantic line breaks:

- [AsciiDoc][asciidoc]
- [CommonMark][commonmark]
- [Haddock][haddock]
- [LaTeX][latex]
- [Markdown][markdown]
- [MediaWiki][mediawiki]
- [MultiMarkdown][multimarkdown]
- [OrgMode][orgmode]
- [reStructuredText][restructuredtext]
- [roff][roff]
- [Typst][typst]

### How do I know when to add semantic line breaks?

Try reading the text out loud,
as if you were speaking to an audience.
Anywhere that you pause for emphasis
or to take a breath
is usually a good candidate for a semantic line break.

### How do I use semantic line breaks with dashes?

Compatible markup languages join consecutive lines with a space,
so a line break after an em dash preserves the rendered output
only when the dash is already set off by spaces:

<pre>
The food — which was delicious —
reminded me of home.
</pre>

If you write em dashes without surrounding spaces,
keep the dash and the words on either side of it on the same line,
and break at the next clause or sentence boundary instead:

<pre>
The food—which was delicious—reminded me of home.
</pre>

The same applies to a spaced en dash (–),
which some style guides prefer.

### How do I migrate existing prose to use semantic line breaks?

There is no need to rewrite or reformat an entire document all at once.
The recommended migration path for an existing document
is to use semantic line breaks for any new or revised text.
This is often a great opportunity to make an editorial pass over content
since the distinctive appearance of text with semantic line breaks
allows you to quickly identify content that has not been updated.

### How do I use semantic line breaks with Git?

The default Git diff options emphasize line changes
in a way that may obscure certain revisions to text with semantic line breaks.
You can pass the `--word-diff` option to the `git diff` command
for better results.

```shell
git diff --word-diff
```

### How do I use semantic line breaks with AI?

The [SemBr skill][sembr-skills] helps your coding agent
apply semantic line breaks to prose.
It works with agents that support the [Agent Skills standard][agent-skills],
including Claude Code, Cursor, and Codex.

With Node.js and npm installed,
run this command in your project directory:

```shell
npx skills add sembr/skills
```

The installer lets you select your agent and install the skill for the project.
Then ask your agent:

```text
Use sembr-reformat to apply semantic line breaks to README.md.
Preserve the wording and rendered output.
```

The [SemBr skills guide][sembr-skills]
covers agent-specific installation, use across projects,
updates, removal, and manual setup.

### Are there tools that apply semantic line breaks automatically?

Yes.
The following community tools insert or check semantic line breaks:

- [sembr][admk-sembr] by admk,
  a transformer-based line breaker for plain text and LaTeX
- [readable][readable] by bobheadxi,
  a Markdown formatter with semantic line breaks
- [panache][panache] by jolars,
  a Markdown, Quarto, and R Markdown formatter with a `semantic` wrap mode
- [badness][badness] by jolars,
  a LaTeX formatter with a `semantic` wrap mode
- [snapper][snapper] by TurtleTech-ehf,
  a formatter for Org, LaTeX, Markdown, reStructuredText, and plain text,
  with an [Android app][snapper-android]
- [semantic-linefeeds][semantic-linefeeds] by arloliu,
  a post-edit hook that checks what AI coding agents write
- [sentence_lines.lua][casile-filter] from CaSILE,
  a Pandoc filter for English and Turkish prose
- [semantic-linebreaker][semantic-linebreaker] by waldyrious,
  a browser-based utility

### How do I force a line break?

Some lightweight markup languages provide a dedicated syntax for line breaks,
some support line breaks using the inline HTML element `<br>`[^1],
and some do both.

| Language | Syntax | Inline HTML |
| --- | --- | --- |
| AsciiDoc | A trailing space followed by a plus sign (`+`) | Not supported |
| CommonMark | A trailing backslash (`\`), or two or more trailing spaces (`␣␣`) | Supported |
| Markdown | Two or more trailing spaces (`␣␣`)[^2] | Supported |
| MediaWiki | None | Supported |
| Org mode | Two trailing backslashes (`\\`) | Not supported |
| reStructuredText | Leading vertical line (`\|`) in a [line block][rst-line-block] | Not supported |

[^1]: The _Line Break_ element is represented as an empty tag (`<br>`) in HTML, and either a tag pair (`<br></br>`) or a self-closing tag (`<br />`) in XHTML.

[^2]: Although Markdown and CommonMark allow two or more trailing spaces (shown above as `␣␣`) to indicate breaks between consecutive lines, this syntax is incompatible with tools that automatically strip trailing whitespace.

## About

The Semantic Line Breaks specification is authored by [Mattt][mattt].

This specification is an attempt to encapsulate
best practices that I've encountered
while working on technical writing teams at several different companies.
It follows the general structure of the
[Semantic Versioning specification][semver] by Tom Preston-Werner.

In the process of developing this document,
I came across
[this excellent blog post][one-sentence-per-line] by Brandon Rhodes
that includes extensive research about the origin of this technique.

If you’d like to leave feedback, please
[open an issue on GitHub][github-issues].

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)][cc-by-4.0]

[admk-sembr]: https://github.com/admk/sembr
[agent-skills]: https://agentskills.io/home
[asciidoc]: http://asciidoc.org
[badness]: https://badness.dev
[casile-filter]: https://github.com/sile-typesetter/casile/blob/master/pandoc-filters/sentence_lines.lua
[cc-by-4.0]: https://creativecommons.org/licenses/by/4.0/
[commonmark]: http://commonmark.org
[github-issues]: https://github.com/sembr/specification/issues
[haddock]: https://www.haskell.org/haddock/doc/html/
[latex]: https://www.latex-project.org/
[markdown]: https://daringfireball.net/projects/markdown/
[mattt]: https://mat.tt
[mediawiki]: https://www.mediawiki.org/wiki/Help:Formatting
[multimarkdown]: http://fletcherpenney.net/multimarkdown/
[one-sentence-per-line]: http://rhodesmill.org/brandon/2012/one-sentence-per-line/
[orgmode]: http://orgmode.org
[panache]: https://github.com/jolars/panache
[readable]: https://github.com/bobheadxi/readable
[restructuredtext]: http://docutils.sourceforge.net/rst.html
[rfc2119]: https://www.ietf.org/rfc/rfc2119.txt
[roff]: https://www.gnu.org/software/groff/manual/groff.html#Filling
[rst-line-block]: https://docutils.sourceforge.io/docs/ref/rst/restructuredtext.html#line-blocks
[semantic-linebreaker]: https://github.com/waldyrious/semantic-linebreaker
[semantic-linefeeds]: https://github.com/arloliu/semantic-linefeeds
[sembr-skills]: https://github.com/sembr/skills
[semver]: http://semver.org
[snapper]: https://github.com/TurtleTech-ehf/snapper
[snapper-android]: https://play.google.com/store/apps/details?id=us.turtletech.snapper
[typst]: https://typst.app/docs/reference/syntax/
[udhr]: http://www.un.org/en/universal-declaration-human-rights/
