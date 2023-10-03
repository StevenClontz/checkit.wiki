SpaTeXt is an XML vocabulary based upon [PreTeXt](https://pretextbook.org) project. SpaTeXt is isomorphic to a subset of PreTeXt, but written for use in apps ("SPA" is an initialism for "Single Page Apps" such as the CheckIt Viewer) rather than being compiled locally before distribution.

In CheckIt, templates are written using [Mustache](https://mustache.github.io/) to inject randomized data created by a [generator](SageMath-generators) into a SpaTeXt document.

SpaTeXt templates (without Mustache) can be previewed at https://spatext.clontz.org/0.2/

The following tags are currently supported.

## Structural Tags

These tags can only contain other structural or content tags. Any bare text nodes are ignored.

- `<knowl mode="exercise">`

  An exercise. May have a `<title>`.
  May have an `<intro>` and `<outtro>`.
  Either contains `<content>` or has several sub`<knowl>`s (subtasks).

- `<title>`

  The title or header content for its parent tag.
  Contains only bare text nodes and `<m>`.

- `<intro>`

  Contains content tags. Appears first, usually to introduce several
  subtasks (given as sub`<knowl>`s).

- `<content>`

  Contains content tags. Describes the task that the learner should
  complete.

- `<outtro>`

  Contains content tags. Describes the "final answer" to the corresponding task.

## Content Tags

These tags are used to describe content to be displayed to the reader.

- `<p>`

  A paragraph of content. Contains bare text nodes and mathematical/formatting tags.

- `<list>`

  An unordered list. Contains only `<item>` list items. (Ordered lists are not curently
  supported, but often an ordered list is really a sequence of subtasks and should be
  created as sub`<knowl>`s instead.)

    - `<item>`

      An item of a list. Contains content tags (bare text nodes are ignored).

## Math/formatting Tags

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
