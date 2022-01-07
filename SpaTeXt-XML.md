SpaTeXt is an XML vocabulary based upon [PreTeXt](https://pretextbook.org) project. SpaTeXt is isomorphic to a subset of PreTeXt, but written for use in apps ("SPA" is an initialism for "Single Page Apps" such as the CheckIt Viewer) rather than being compiled locally before distribution.

In CheckIt, templates are written using [Mustache](https://mustache.github.io/) to inject randomized data created by a [generator](generators) into a SpaTeXt document.

The following tags are currently supported.

## Structural Tags

These tags can only contain other structural or content tags. Any bare text nodes are ignored.

- `<exercise>`

  An exercise. Contains a `<statement>` and either an `<answer>` or several `<task>`s.

- `<task>`

  A task within an exercise. Contains a `<statement>` and either an `<answer>` or 
  several sub`<task>`s.

- `<statement>`

  The question to be answered or work to be completed, or introduces several sub`<task>`s.
  Contains content tags.

- `<answer>`

  The "final" answer to the exercise/task. Contains content tags.

## Content Tags

These tags (similar to HTML) are used to describe content to be displayed to the reader.

- `<title>`

  The title or header content for its parent tag. Should be the only title for its parent
  and is displayed before any other content. Contains only bare text nodes and `<m>`.

- `<p>`

  A paragraph of content. Contains bare text nodes and mathematical/formatting tags.

- `<ul>`

  An unordered list. Contains only `<li>` list items.

## List Tags

Tags only used within lists.

- `<li>`

  An item of a list. Contains content tags (bare text nodes are ignored).

## Mathematical/Formatting Tags

These tags generally contain bare text nodes and mathematical/formatting tags.

- `<m>`

  Mathematical notation expressed as LaTeX. Only contains bare text nodes. Supports one attribute:

  - `style="inline"` (default) or `"display"`

  - Can use `<me>` in place of `<m style="display">`

- `<q>`

  "Quoted" text. (Use this for optimal display in both HTML-based outputs and LaTeX.)

- `<c>`

  `Code` style text. Only contains bare text nodes.

- `<em>`

  **Emphasized** text.
  
- `<url>`

  A [hyperlink](#). Only contains bare text nodes, the displayed text.
  One required attribute (which is displayed if the element has no content):

  - `href="https://example.org"`
