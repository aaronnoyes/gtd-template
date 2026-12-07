# My GTD system

A Getting Things Done setup made of plain markdown files. No app required.
Open this folder in any text editor (or hand it to an AI assistant) and work.

## The files

| File | What goes in it | GTD bucket |
|---|---|---|
| `inbox.md` | Anything that has your attention, unprocessed | Capture |
| `next-actions.md` | Your own next physical actions, grouped by context | Next Actions |
| `projects.md` | Every outcome that needs more than one action | Projects list |
| `projects/` | Notes, plans and support material for a project (only when needed) | Project support |
| `waiting-for.md` | Things other people owe you | Waiting For |
| `someday-maybe.md` | Things you might do, but aren't committed to now | Someday/Maybe |
| `tickler.md` | Things to resurface on a future date | Tickler |
| `areas.md` | Ongoing roles and responsibilities (fill in later) | Areas of Focus |
| `reference/` | Information worth keeping, no action attached | Reference |
| `reviews/weekly-review.md` | The weekly checklist | Reflect |
| `archive/done.md` | Completed actions and projects | — |

Appointments and anything that must happen at a set time stay in your **real
calendar app**. Markdown can't buzz your phone. Everything else lives here.

## Writing conventions

Keep these few rules and both you and an AI can read the files reliably.

- **One item per line**, as a checkbox: `- [ ] Call Fred re: repair shop name`
- **Start every next action with a verb.** "Email", "Call", "Buy", "Draft", "Find".
  "Taxes" is not an action. "Find last year's tax return in filing cabinet" is.
- **Link actions to projects with a `+tag`**: `- [ ] Call Fred re: repair shop +fix-car`
  The tag matches the project's line in `projects.md`.
- **Dates are always `YYYY-MM-DD`.** They sort correctly and are easy to search.
- **Done = tick it**: `- [x] ...`. Ticked lines get moved to `archive/done.md`
  during the weekly review, with the date.
- **Contexts are `##` headings** in `next-actions.md` (`## @calls`, `## @home` ...).
  Add or remove them to fit your life. Avoid a "misc" heading.

## Daily use (5 minutes)

1. **Capture all day.** Add a line to `inbox.md`. Don't decide anything yet.
   On your phone, any notes app is fine. Sweep it into `inbox.md` later.
2. **Check `tickler.md`** for anything dated today or earlier. Move it to the inbox.
3. **Check your calendar.**
4. **Work from `next-actions.md`.** Look at the section for where you are.
   Pick by: context → time available → energy → what matters most.

## Processing the inbox (whenever it fills up)

Take the top line. Decide. Delete it from the inbox. Repeat until empty.

```
Is it actionable?
├─ No  → delete it, or move to someday-maybe.md, tickler.md, or reference/
└─ Yes → What's the next physical action?
         ├─ Under 2 minutes      → do it now
         ├─ Someone else's to do → hand it off, log it in waiting-for.md with today's date
         ├─ Needs a set day/time → calendar app
         └─ Otherwise            → next-actions.md under the right @context
         Needs more than one action? → also add the outcome to projects.md
```

Never leave an item in the inbox "for later". Deciding is the whole job.

## Weekly review (about an hour)

Follow `reviews/weekly-review.md`. This is the habit that keeps the system
trustworthy. If you skip it, your brain goes back to holding everything.

## Using it with an AI

Point the assistant at this folder. It should read `AGENTS.md` first, which
explains these rules. Things you can ask:

- "Process my inbox." It goes line by line and asks you only what it can't decide.
- "Run my weekly review with me." It walks the checklist and flags projects
  with no next action and stale waiting-fors.
- "I'm at home with 30 minutes and low energy. What should I do?"
- "Brain dump:" followed by a messy paragraph. It splits it into inbox lines.
- "Plan the +fix-car project." It creates `projects/fix-car.md` using the
  natural planning steps (purpose, outcome, brainstorm, organize, next actions).

Everything still works by hand. The AI only edits the same files you would.

## Tips

- Keep this folder in something that syncs (iCloud Drive, Dropbox, OneDrive,
  Google Drive) so your phone can reach `inbox.md`.
- If you're comfortable with git, commit after each weekly review. You get a
  full history for free.
- Start small. Inbox, next actions, projects, waiting for, and the weekly
  review are the whole engine. The other files can stay nearly empty for weeks.
