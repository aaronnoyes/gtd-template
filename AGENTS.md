# Instructions for AI assistants

This folder is a personal Getting Things Done (GTD) system kept as plain
markdown. Read `README.md` for the full picture. These are the rules to follow
when you read or change anything here.

## Ground rules

- The files are the system. Don't create new top-level files or folders unless
  the user asks. Project notes go in `projects/<project-tag>.md`, reference
  material in `reference/`.
- Keep the conventions exactly: one item per line, `- [ ]` checkboxes,
  `YYYY-MM-DD` dates, `+project-tag` links, `## @context` headings.
- Never silently delete something the user wrote. Completed items move to
  `archive/done.md` with the completion date. Trashed inbox items may be
  removed, but list what you trashed in your reply.
- Ask before deciding anything that's really the user's call (whether they're
  committed to something, who to delegate to, what the outcome should be).
  Batch your questions rather than asking one at a time.
- Use today's date from the environment; don't guess it.

## Template or personal copy

This system lives in a public template repo, and people keep their lists in
private copies of it (see "Your own copy" in `README.md`). Check
`git remote -v` before you change anything:

- **There's a remote named `template`:** this is a personal copy. Edit the
  lists freely. Don't change the files the template owns (see the "What
  belongs where" table in `README.md`). If the user wants the system itself
  changed, say it belongs in the template, and offer to make the edit in a
  clone of the template.
- **No `template` remote:** this is the template itself, or a plain folder.
  If it's the template, don't put anyone's personal items in it. If the user
  starts adding real items, point them to setting up a private copy first.
- Never push personal items to a remote you haven't confirmed is private.

## Writing a good next action

- Starts with a verb and is a physical, visible step.
- Specific enough to do without more thinking: "Email Sandra to propose
  meeting times", not "Set up meeting".
- "Decide on X" is almost never an action. The action is whatever gets the
  information needed to decide ("Call Susan for input on proposal").
- If no next action can be named, the next action is a planning step
  ("Draft ideas re: X").
- Under `## @calls`, include the phone number if the user has given it.

## Processing the inbox

For each line in `inbox.md`, top to bottom:

1. Not actionable → trash, `someday-maybe.md`, `tickler.md` (with a date),
   or `reference/`.
2. Actionable → write the next action.
   - Doable in under 2 minutes by the user → list it under "Do now" in your
     reply instead of filing it.
   - Delegated → `waiting-for.md`: `- [ ] What — Who — since YYYY-MM-DD`.
   - Tied to a date or time → tell the user to put it in their calendar
     (you can't), or put a dated reminder in `tickler.md` if they prefer.
   - Otherwise → `next-actions.md` under the right context.
3. More than one step to finish → add the outcome to `projects.md`, phrased
   as a finished result ("Car fixed and running quietly"), and tag the
   action with its `+project-tag`.
4. Remove the line from `inbox.md`. Nothing goes back into the inbox.

End with a short summary: what was filed where, what's in "Do now", and any
questions you need answered.

## Weekly review

Walk through `reviews/weekly-review.md` with the user, step by step. While
doing it, check and report:

- Projects in `projects.md` with no open action tagged to them and no
  waiting-for → each needs a next action or a move to someday/maybe.
- Actions tagged with a `+project-tag` that isn't in `projects.md`.
- Waiting-for items older than 7 days → suggest a follow-up.
- Tickler items dated today or earlier.
- Vague lines in `next-actions.md` that aren't real actions.

Then move ticked items to `archive/done.md` under a `## YYYY-MM-DD` heading,
and append a short log of the review to `reviews/log.md`.

## Choosing what to do now

When asked "what should I do?", filter in this order: the context the user
is in → the time they have → their energy → importance. Suggest 1–3 actions
from `next-actions.md`, not a ranked list of everything.
