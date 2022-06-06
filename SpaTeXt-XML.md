SpaTeXt is an XML vocabulary based upon [PreTeXt](https://pretextbook.org) project. SpaTeXt is isomorphic to a subset of PreTeXt, but written for use in apps ("SPA" is an initialism for "Single Page Apps" such as the CheckIt Viewer) rather than being compiled locally before distribution.

In CheckIt, templates are written using [Mustache](https://mustache.github.io/) to inject randomized data created by a [generator](generators) into a SpaTeXt document.

The following tags are currently supported.

## Structural Tags

These tags can only contain other structural or content tags. Any bare text nodes are ignored.

- `<knowl mode="exercise">`

  An exercise. May have a `<title>`.
  May have an `<intro>` and `<outtro mode="answer">`.
  Either contains `<content>` or has several sub`<knowl>`s.

- `<title>`

  The title or header content for its parent tag.
  Contains only bare text nodes and `<m>`.

- `<intro>`, `<content>`, `<outtro>`

  Contains content tags.

## Content Tags

These tags are used to describe content to be displayed to the reader.

- `<p>`

  A paragraph of content. Contains bare text nodes and mathematical/formatting tags.

- `<list>`

  An unordered list. Contains only `<item>` list items.

## List Tags

Tags only used within lists.

- `<item>`

  An item of a list. Contains content tags (bare text nodes are ignored).

## Paragraph Tags

These tags generally contain bare text nodes and mathematical/formatting tags.

- `<m>`

  Mathematical notation expressed as LaTeX. Only contains bare text nodes. Supports one attribute:

  - `mode="inline"` (default) or `"display"`

  - Can use `<me>` in place of `<m mode="display">`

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
  
- `<image>`

  An image. Its `@source` attribute is a relative link to the location of the image.
  Its `@remote` attribute is a URL to preceed the source when the image is hosted
  elsewhere. For example, `<image remote="https://example.org" source="image/foo.png"/>`
  embeds an image located at `https://example.org/image/foo.png` in HTML builds,
  and looks for an image located at `image/foo.png` in LaTeX builds.
