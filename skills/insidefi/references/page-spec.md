# The page spec

A page spec is what you send to make a page. InsideFi's own page builder draws it, the same code a person's editor runs, so a page you make is the same kind of page as one a person makes. You send blocks and words, not HTML, CSS or scripts.

`list_templates` gives every name this file uses: `pages` lists the starters and prebuilt sections, `blocks` the blocks with the fields each takes, the blocks each may hold, and the style keys it allows.

## 1. The two forms

A spec is one of two things.

**A starter.** `{ "template": "quote-hero" }`. The safest path and the best-looking page. The 7 starters are `quote-hero`, `advertorial` and `listicle` (landers), `quiz-funnel` and `plan-compare` (offers), `call-now` and `next-steps` (thank-you pages). Make the page from a starter, then change its words by ref (section 4).

**Sections.** `{ "sections": [ ... ] }`, top to bottom. Each section is one node:

- `{ "preset": "faq" }`: a prebuilt section, dropped whole. At the top level use one whose root is a section: `hero`, `hero-split`, `features`, `stats`, `testimonials`, `pricing`, `faq`, `cta`, `video`, `contact`, `footer`. The others (`two-buttons`, `feature-card`, `checklist`, `three-cards` and so on) go inside a section.
- `{ "block": "section", "content": { ... }, "style": { ... }, "children": [ ... ] }`: one block, with its fields, its own style and the blocks inside it.

```json
{
  "sections": [
    { "preset": "hero" },
    {
      "block": "section",
      "content": { "anchor": "quiz" },
      "children": [
        {
          "block": "heading",
          "content": { "text": "See the plans you qualify for", "level": "h2" }
        },
        { "block": "quiz", "content": { "quizId": "qz_7fk3d2" } }
      ]
    },
    { "preset": "faq" },
    { "preset": "footer" }
  ]
}
```

## 2. Blocks and their fields

The 25 blocks: `section`, `container`, `row`, `column`, `grid`, `columns-stack`, `card`, `heading`, `paragraph`, `list`, `image`, `icon`, `badge`, `video`, `button`, `link`, `divider`, `spacer`, `accordion` and `accordion-item`, `tabs` and `tab`, `quiz`, `form` and `form-field`.

- Words: `heading` takes `text` and `level` (h1, h2 or h3); `paragraph` takes `text`; `list` takes `items` (a list of words) and `ordered`.
- Links: `button` takes `label`, `href`, `variant` (primary, ghost or link), `size`, `fullWidth` and `newTab`; `link` takes `text` and `href`. A link is http, https, mailto or tel, a path such as `/thank-you`, or a `#name` that points at a section's `anchor`.
- Pictures: `image` takes `src`, `alt` and `href`. `src` must be one of the workspace's page images: take its `url` from `list_images`. When the person names a picture on the web, such as their logo, `add_image_from_link` adds it first and answers its `url`. Use only a picture the person may use. Give every picture an `alt` text. A picture from anywhere else is refused; a person uploads a new one in the app.
- A quiz: the `quiz` block takes `quizId`, the quiz's public id (`publicId` from `get_quiz`, such as `qz_7fk3d2`). Publish the quiz before the page, or the page's check says so.
- A video: `video` takes a YouTube, Vimeo or Loom `url`, a `title` and an `aspect`.
- A form: `form` holds `form-field` blocks (`type`, `label`, `name`, `required`).

What a block may hold, and how deep, is the editor's own rule. A block in the wrong place is refused with its path.

## 3. Style

A block's `style` is a few plain CSS properties, written as that block's own rules: `{ "background-color": "#0f172a", "padding-top": "48px" }`. Use only the style keys `list_templates` gives for that block. A value is short and plain: no `url(`, no braces, no semicolons, no comments, no scripts. There is no page-wide theme: to use the workspace's colour, set it on the blocks that need it (`get_workspace` gives the accent colour). A page drawn this way uses the default font.

## 4. Changes by ref

To change a page that exists, send changes, not a whole new spec. A person may have styled it by hand, and a whole spec throws that away.

Read the outline first: `get_page` gives each section and block a `ref`, its place in the page. `3` is the third section; `3.2` is the second block inside it. A ref holds only for the `draftRevision` you read it at, so send that as `expectedRevision`.

| Change                                                                  | What it does                                             |
| ----------------------------------------------------------------------- | -------------------------------------------------------- |
| `{ "ref": "1.2", "content": { "text": "Compare plans in 2 minutes" } }` | Sets fields of the block at that ref                     |
| `{ "ref": "1.3", "style": { "background-color": "#16a34a" } }`          | Sets its style                                           |
| `{ "insert": { "preset": "testimonials" }, "at": 3 }`                   | Puts a section at place 3; leave `at` out to add it last |
| `{ "remove": "4" }`                                                     | Takes section 4 out                                      |
| `{ "move": "5", "to": 2 }`                                              | Moves section 5 to place 2                               |
| `{ "replace": "2", "with": { "preset": "hero-split" } }`                | Puts a new section where section 2 was                   |

Each change reads refs against the page as it stands after the changes before it. If anyone saved the page since you read it, the call is refused with `stale`: read the outline again and send the changes again.

## 5. What comes back

`create_page`, `update_page_content` and `preview_page` answer what the builder `removed` (anything unsafe it took out) and its `warnings` (a picture with no alt text, a link that goes nowhere, a quiz block with no quiz picked). Fix them before you check a publish. When the spec itself is wrong, the call is refused with `bad_input` and every problem at once, each with its path, such as `spec.sections[2].children[0].content.href`. Fix each one and send the call again.

## 6. The legal lines

Every starter ends with a footer section that holds the page's small print. Keep it: `check_page` warns when a page made from a starter has lost it.
