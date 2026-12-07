# GTD in plain markdown

A Getting Things Done setup made of plain markdown files. No app required.
Open this folder in any text editor (or hand it to an AI assistant) and work.

This repo is a **template**: the system with empty lists. Keep your own lists
in a private copy that can still pull in improvements from here. See
[Your own copy](#your-own-copy) below.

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

## Your own copy

This repo holds only the system. Your actual lists go in a **private copy**,
one per place you use it (for example one at home, one at work). Each copy
keeps this repo as a second remote named `template`, so you can pull in
improvements later.

### Set up a copy

1. Create an **empty private repo** on GitHub (no README, no license),
   for example `gtd-personal`.
2. Clone the template and point it at your private repo:

   ```bash
   git clone git@github.com:aaronnoyes/gtd-template.git gtd-personal
   cd gtd-personal
   git remote rename origin template
   git remote add origin git@github.com:<you>/gtd-personal.git
   git push -u origin main
   ```

From now on, plain `git push` and `git pull` go to your private repo.
Nothing you write is pushed to the public template.

To turn an existing clone of the template into a copy, run the same
`git remote` commands and the `git push` command from step 2 inside it.

### Get template updates

```bash
git pull template main
```

Commit or stash your own changes first. Then `git push` to save the merge in
your private repo.

### Change the system

Make system changes **in the template**, then pull them into each copy.
Work in a separate clone of the template, commit and push there, then run
`git pull template main` in each copy.

If you already changed a system file in a copy, commit only that change on
its own. Then copy it across with `git cherry-pick <commit>` in a clone of
the template.

### What belongs where

Merges stay painless if each file has one owner:

| Owned by the template (don't edit in a copy) | Owned by your copy |
|---|---|
| `README.md`, `AGENTS.md` | The items in every list file |
| `projects/_template.md` | `projects/<tag>.md` |
| `reviews/weekly-review.md` | `reviews/log.md` entries |
| `reference/README.md` | Everything else in `reference/` |
| The intro text at the top of each list file | `archive/done.md` entries |

Adding, renaming or removing `## @context` headings and `projects.md`
sections in your copy is fine. They're yours to fit to your life. If a
pull ever conflicts, keep your items and take the template's wording.

## Tips

- Keep this folder in something that syncs (Syncthing, iCloud Drive, Dropbox,
  OneDrive, Google Drive) so your phone can reach `inbox.md`.
- Commit and push after each weekly review. You get a full history for free.
- Start small. Inbox, next actions, projects, waiting for, and the weekly
  review are the whole engine. The other files can stay nearly empty for weeks.
