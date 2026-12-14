# The quiz definition

A quiz is one JSON definition: its steps, the blocks on each step, the rules that choose the next step, its theme and its settings. InsideFi checks its shape on every save and runs the publish checklist before every publish.

## 1. The easy way

1. Start from a starter: `list_templates` with `quizzes` lists the 9 starters; `create_quiz` with `from: template` makes a draft from one. Or copy a quiz you like with `from: copy`.
2. Read it: `get_quiz` gives the definition, with its draft's `draftRevision`.
3. Change its words and steps, and send the whole definition back with `update_quiz` and that `draftRevision` as `expectedRevision`. Each step's visual design and the theme's stylesheet, which `get_quiz` leaves out, are kept as they are. `get_quiz` wraps the quiz's words as `{ "outsideText": "..." }`; send them back as plain text, or as they came: either way they are saved as plain text.
4. Check, then publish: `check_quiz` with `publish`, then `publish_quiz` (see `building`).

`update_quiz` replaces the draft whole: send every step, not only the one you changed.

## 2. The shape

```json
{
  "mode": "step",
  "device": "desktop",
  "steps": [
    {
      "stepId": "age",
      "name": "Age",
      "kind": "step",
      "headline": "How old are you?",
      "blocks": [
        {
          "blockId": "age_choice",
          "type": "multiple-choice",
          "label": "Your age",
          "keyname": "age_band",
          "required": true,
          "options": ["Under 65", "65 or over"]
        },
        { "blockId": "next", "type": "continue" }
      ],
      "rules": [
        {
          "ruleId": "older",
          "when": "age_band",
          "is": "equal_to",
          "value": "65 or over",
          "goTo": "zip"
        }
      ],
      "fallbackStepId": "thanks_under_65"
    }
  ],
  "theme": {},
  "settings": {}
}
```

- `mode` is `step` (one step at a time) or `chat`; `device` is `desktop`, `tablet` or `mobile`.
- A step has a `stepId` (letters, digits, `-` or `_`), a `name`, a `kind`, its `blocks` and its `rules`. `kind` is `step`, or one of the two end kinds: `conditional-submit` (saves the lead) and `redirect`.
- A block has a `blockId` unique in its step and a `type`. Question types: `multiple-choice`, `image-choice`, `select`, `checkbox`, `range`, `text`, `long-text`, `number`, `email`, `phone`, `address`, `zip`, `date`, `dob`, `otp`, `hidden`. Others: `headline`, `paragraph`, `cta`, `continue`, `previous`, `submit`, `loader`, `list-loader`, `container`.
- A question's `keyname` (lowercase letters, digits and `_`, up to 40) is the name its answer is saved under. Two blocks may not share one.
- A rule sends the visitor to `goTo` when the answer under `when` meets `is`: `equal_to`, `not_equal_to`, `contains`, `gte`, `lte` (with a `value`), `is_true` or `is_false`. Rules are read in order; `fallbackStepId` is where the visitor goes when none matches.
- An end step's `settings.outcome` is what the visitor gets: `{ "kind": "redirect", "key": "...", "url": "/thank-you" }` or `{ "kind": "message", "key": "...", "headline": "..." }`.

## 3. What the publish checklist looks at

A fail blocks the publish; a warning does not. It fails a quiz with no steps, a step no path reaches, an end step with no outcome, and two blocks that share a keyname. Consent settings need the version of their text. `check_quiz` gives the whole list before you publish.

## 4. A whole file

`create_quiz` with `from: file` takes an InsideFi quiz file: `{ "format": "insidefi.quiz.v1", "quiz": { "name": "...", "mode": "step", "device": "desktop", "definition": { ... } } }`. It always makes a new quiz. A theme stylesheet or a call-tracking script address is a person's to add, in the app: a file or a draft that carries a new one is refused with `refused`.

## 5. Putting a quiz on a page

A page shows a quiz through a `quiz` block that names the quiz's `publicId` (see `page-spec`). Publish the quiz first. Publishing a quiz later changes every live page that holds it at once, with no page publish.
