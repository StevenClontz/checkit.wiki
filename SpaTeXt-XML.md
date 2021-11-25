SpaTeXt is an XML vocabulary based upon [PreTeXt](https://pretextbook.org) project. SpaTeXt is isomorphic to a subset of PreTeXt, but written for use in apps ("SPA" is an initialism for "Single Page Apps" such as the CheckIt Viewer) rather than being compiled locally before distribution.

In CheckIt, templates are written using [Mustache](https://mustache.github.io/) to inject randomized data created by a [generator](generators) into a SpaTeXt document.

The following tags are currently supported.

## Structural Tags

These tags can only contain other structural or content tags. Any bare text nodes are ignored.

- `<exercise>`

  Represents an exercise. Contains a `<statement>` and either an `<answer>` or several `<task>`s.

- `<task>`

  Represents a task within an exercise. Contains a `<statement>` and either an `<answer>` or 
  several sub`<task>`s.

- `<statement>`

  Describes the question to be answered or work to be completed, or introduces several sub`<task>`s.
  Contains content tags.

## Content Tags

These tags (similar to HTML) are used to describe content to be displayed to the reader.

- `<title>`

  Describes the title or header content for its parent tag. Should be the only title for its parent
  and is displayed before any other content. Contains only bare text nodes and `<m>`.

- `<p>`

  Describes a paragraph of content. Contains bare text nodes and mathematical/formatting tags.

- `<ul>`

  Represents an unordered list. Contains only `<li>` list items.

## List Tags

Tags only used within lists.

- `<li>`

  Represents an item of a list. Contains content tags (bare text nodes are ignored).

## Mathematical/Formatting Tags

These tags contain only bare text nodes.

- `<m>`

  Describes mathematical notation using LaTeX. Supports one attribute:

  - `style="inline"` (default) or `"display"`

- `<q>`

  Describes "quoted" text.

- `<c>`

  Describes `code` style text.

- `<em>`

  Describes **emphasized** text.
  
- `<url>`

  Describes a hyperlink. Text node is the displayed text, with one required attribute:

  - `href="https://example.org"`
