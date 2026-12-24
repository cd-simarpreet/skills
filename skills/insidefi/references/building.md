# Building and going live

How to build pages and quizzes with the connector, and how to put them live. Everything you make starts as a draft that a person can open in the app. Nothing reaches a visitor until it is published.

## 1. A funnel, in order

1. Find or make the project: `list_projects`, or `create_project`.
2. Make the quiz: `create_quiz` from a starter, then `update_quiz` (see `quiz-definition`).
3. Publish the quiz: `check_quiz`, then `publish_quiz`. A page can only show a published quiz.
4. Make the page: `list_templates` and `list_images` for the names and pictures you may use (`add_image_from_link` adds a picture from a public https link), then `create_page` from a page spec (see `page-spec`). Put the quiz on it with a `quiz` block.
5. Look at it: `preview_page` answers a desktop and a phone picture, its sections in order, and `appUrl`, the page in InsideFi's app (it asks for sign-in). Show the person both.
6. Fix it by ref: `update_page_content` with changes read from `get_page`'s outline. SEO and tracking: `update_page_settings`.
7. Publish the page: `check_page`, then `publish_page`.

## 2. Check first, then act

An action that changes what visitors see needs a check token from its check:

| Action                                                                                             | Its check                          |
| -------------------------------------------------------------------------------------------------- | ---------------------------------- |
| `publish_page`; `set_page_status` unpublish, archive, delete, move or purge; `change_page_address` | `check_page` with `for` the action |
| `publish_quiz`; `set_quiz_status` rollback, delete or undelete                                     | `check_quiz` with `for` the action |

1. Call the check with exactly the input the action will be sent: for `publish_page` the same `note` and `confirmNewRun`; for `change_page_address` the same `expectedRevision`, `name`, `type` and `path`; for a move the same `toProjectId`; for a quiz rollback the same `versionLabel`. The token covers that input and nothing else.
2. Show the person what the check says: `changes` (what visitors will see), `checks` (warnings and fails), `alsoAffects` (the campaigns whose link opens the page, the tests on it, the live pages that hold the quiz), and whether `canProceed`.
3. Act only with their yes, and send the `checkToken`. It lasts 15 minutes.

If anything the check covered changed in between, the action is refused with `stale`, and `needs.checkWith` names the check to run again. Run it, show the person the new answer, and ask again.

A check that answers `live: false` hands out no token: the action reaches no visitor (deleting or moving a draft page, for one). Send the action with no token. Do not decide this yourself: InsideFi decides for each call, and tells you when a check is needed.

Two page actions need a word of their own:

- **A move to another project.** A published page then answers at that project's address. It is refused while an active or paused campaign uses the page: a campaign's pages stay in its project.
- **A purge** deletes a deleted page for good, now instead of after 30 days. It cannot be undone: say so, and wait for a clear yes. It always needs its check.

## 3. Levels

A connection made at the Build drafts level makes and changes drafts. A live action, and a few moves InsideFi's roles keep for the publish level whatever the item's state (unpublishing, archiving or un-archiving a page; copying an old quiz version into the draft), are refused with `level_too_low`, which names the level. Tell the person they can publish from the app, or that an admin can make a token at the Build and publish level.

## 4. Safe repeats

`create_page`, `create_quiz`, `create_project` and a new report, view, segment or copy in `save_report` take a `requestId`. Make a new one for each new thing. After a timeout, send the same call with the same `requestId`: the thing is made once, and the answer says `replayed: true`.

A change that names a revision (`expectedRevision`, or `save_report`'s `updatedAt`) is safe to repeat: a repeat is refused with `stale`, because the first one already moved the revision. Read the item again before you say anything.

## 5. Has it reached visitors?

Every change answers `delivery`:

- `complete`: everything it set off has been written. Say it is live.
- `pending`: some addresses or pages are still being rewritten. Say so; read the page or quiz again in a minute before you say it is done.
- `failed`: it stopped. Tell the person what `needs` says.

When `delivery` is null, `deliveryNote` says InsideFi did not report it: read the item again before you call it live.

## 6. What only a person does

Some inputs are a person's, in the app, and are refused with `refused`: a page's head or body code, a quiz's stylesheet or call-tracking script, a copy into another project or workspace, and replacing a quiz from a file. No tool makes a public preview link: give the person `appUrl`, which asks for sign-in, and let them share the page from the app.

## 7. When page drawing is busy or down

InsideFi draws pages on its own servers. When it cannot draw, `create_page`, `update_page_content` and `publish_page` are refused with `master_unavailable` and change nothing. The message says which case it is:

- **"page drawing is busy"**: many pages are being drawn at once. Try again in a minute.
- **"page drawing is unavailable"**: page drawing is not working on InsideFi's side. Try once more after a minute, in case a deploy was restarting it. If it is refused again, stop: more tries will not help. Tell the person that page drawing is down and InsideFi has to fix it. Drafts already saved are safe.

`preview_page` still answers the sections and `appUrl`, with no pictures, and says so. Call it once more after a minute; if there are still no pictures, page drawing is down.
