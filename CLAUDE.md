# Thermo To Do — notes for any AI or person working on it

Thermo To Do is Tay's work planner: tasks, daily routines, a five-day strip for moving between days, and a big DNA helix that lights up as the day gets done. It is one page, published with GitHub Pages at `https://calvinproulx-ai.github.io/thermo-to-do/`. The Family HQ home page (`https://calvinproulx-ai.github.io/family-hq/`) has a card that opens it, and the "Family HQ" button at the top of this page goes back.

It was built on 8 December 2026 from Tay's own template ("Thermo to do V2.0": dark page, red accents, a DNA helix) on the planner engine of the family's Tay To Do page (repository `tay-to-do`), so the two work the same way.

The file is named `CLAUDE.md` so it matches the family's other repositories. It is the guide for every assistant, whichever one you are, and `AGENTS.md` points here. Read all of it before changing anything.

## The rule that matters most: no task records in this repository

This repository is public and so is the page. The list itself is **not** in these files. It lives in the family's Google Sheet (tab `Thermo`), and each browser that opens the page keeps a working copy (`localStorage`, key `thermo:data`).

- Never put real tasks, routines, project names, people's names or dates from the list into `index.html`, this file, the README, a commit message, a test file or an issue. Use made-up examples such as "Book the room".
- The page reaches the Sheet through the family's web app, which has no password. So **anyone who has the link to the page can see and change the list**. The family chose this on 8 December 2026 so the list is easy to use on every device. These are work notes: keep anything confidential off the list.

## Working together

Two people, each with their own AI assistant, publish to the family's repositories from one shared GitHub account.

1. **Start from the newest copy.** Pull or re-read `main` before every change and read the last few commit messages. Check that `main` has not moved right before you commit.
2. **Raise `VERSION`** near the top of the script in `index.html` on every publish (the date, then a counter: `2026.12.08.3`) and put it in the commit message. The page shows it beside the title and at the foot.
3. **Update this file in the same commit** when you change a rule, the saved format, the sync or the look.
4. **Say what you changed** in the commit message, in plain words.
5. **Never try things out on the live page.** It is connected to the real list: a tick there is a real tick on every device. Test a copy in which requests to `script.google.com` are blocked or answered by a stand-in.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: HTML, CSS and JS in one file. Nothing to build, and nothing loaded from other sites |
| `README.md` | How to use the page, for people |
| `AGENTS.md` | One line that sends other assistants to this file |

The other half is not here: the web app is the Google Apps Script kept in the `family-meals` repository (`apps-script/Code.gs`, the part headed "shared planner lists"). The family's meals site and the Family HQ use the same web app.

## How days work

All dates are plain `YYYY-MM-DD` text on the **New York** calendar (`America/New_York`), wherever the phone is. Date arithmetic is done in UTC so a daylight-saving change never moves a day.

There are three kinds of entry:

- **`once`**: a one-off task with a day (`start`) and the day it was finished (`done`, or `null`).
- **`repeat`**: a repeating task. `start` is its first day and `repeat` says how often (`unit` is `day`, `week`, `month` or `year`; `n` is every how many). Each time it comes up is identified by its own due date. `done` maps a due date to the day that one was finished. `skipped` lists due dates that were skipped. `end`, when set, means no new ones after that day.
- **`daily`**: a daily routine. `checks` lists the days it was ticked. `end`, when set, means it was stopped after that day (it still shows on the days before, with its history).

What shows on a day (`priorityOn` and `itemsFor` in the script):

- **A day still to come** shows only what is due that very day. Unfinished work is not shown early.
- **Today and past days** show every task that was still open that day, so an unfinished task carries forward day after day until it is done. A task finished on a day shows as done on that day and not after it.
- A repeating task that was missed twice shows twice, each labelled with the day it was due. Finishing one late never moves the schedule: the next one is still counted from `start`.
- Monthly and yearly repeats that land on a day the month does not have (the 31st, February 29) use the month's last day.
- Daily routines show on every day from `start` to `end`. They start unticked each day and never pile up.
- Ticking a box records the day being looked at as the day it was finished, or today when looking at a day still to come ("Done early").

Nothing runs overnight and nothing is rewritten at midnight. The list is worked out from the dates each time the page draws: on load, when the day is changed, when the page comes back to the front, and once every 30 seconds in case the New York date has moved on. A page left open on "today" follows to the new day by itself.


## Saved format

```json
{
  "app": "thermo-to-do",
  "v": 1,
  "tasks": [
    {"id": "a1", "kind": "once", "title": "Return the library books", "start": "2026-03-02", "done": null},
    {"id": "a2", "kind": "repeat", "title": "Water the plants", "start": "2026-03-01", "repeat": {"unit": "day", "n": 3}, "end": null, "done": {"2026-03-01": "2026-03-02"}, "skipped": []},
    {"id": "a3", "kind": "daily", "title": "Stretch", "start": "2026-03-01", "end": null, "checks": ["2026-03-01", "2026-03-02"]}
  ]
}
```

- The order of `tasks` is the order they show in.
- `clean()` checks everything read from storage, from a backup or from the Sheet and throws on anything that is not this format. If you add a field, add it to `clean()` or it is dropped on the next load. Keep reading old backups: never make an existing field mean something else. If the format has to change, raise `v` and convert old data on load.
- If the saved list cannot be read, the page starts empty, shows a warning and keeps a copy under `thermo:data:unreadable`. It never writes over a list it could not read without the person doing something first.
- Other keys: `thermo:synced` (the Sheet's rows as this browser last saw them; see "Sync"), `thermo:last-backup` (day of the last backup) and `thermo:before-import` (the list as it was before the last import, one step back).
- The page shares its web address with the family's other pages, so every key must start with `thermo:`.


## Sync

Every browser keeps a working copy, and the Sheet holds the shared one: one row per entry, with the entry's id and the entry as JSON text, in the order the entries show in.

- **Reading:** `GET <web app>?plan=thermo` answers `{ ok, plan, items: [{ id, json }] }`.
- **Writing:** `POST { action: 'plan', plan: 'thermo', ops: [{ op: 'save', id, json }, { op: 'delete', id }] }` and the answer is the list as it stands afterwards. A save for an id that is already there replaces that row where it is; a new id goes at the end.
- **When:** on opening the page, about a second after any change, every 30 seconds while the page is in view, and when the page comes back to the front or the device comes back online. Not while an entry is open for editing.
- **How (`sync()` and `fold()`):** the page remembers the Sheet's rows as it last saw them (`thermo:synced`). Each sync reads the Sheet and compares three things for every entry: what it was, what it is here, what it is in the Sheet. Changed in one place only: that change wins. Changed in both: `blend()` keeps both sets of changes (ticks, skips, a new name, a new day), and where the very same thing was changed in both places the Sheet's version stays. New here: added to the Sheet. Deleted here: deleted there, unless it was changed elsewhere since. Deleted elsewhere: removed here. Then it sends only the rows that differ, in one call.
- **It never asks a question and never pauses.** If the Sheet cannot be reached, changes stay in the browser (they survive closing the page) and go out the next time. The pill at the top right says "Synced" with a time, "Saving…", "Not synced" or "Connecting…", and after a second failed try a notice appears under the score.
- A row the page cannot read (typed into the Sheet by hand, say) is left alone: not shown, not changed, not deleted.
- `pack()` writes an entry as text the same way every time, so two copies compare equal. If you add a field to the saved format, add it to `clean()`, `pack()` and `blend()` together.

## Backup and import

"Backup and import" at the foot of the page is a spare copy outside the Sheet. "Save a backup" downloads the list as a `.json` file and "Copy backup" puts the same text on the clipboard. "Import from a file" and the paste box read one back; importing replaces the shared list on every device, so it asks first. Titles are always shown as plain text, never as HTML.

## Look and feel

Tay's template (a near-black page, white words, red accents, a red rule under the header, boxed sections, the system typeface) turned up loud on 8 December 2026 at the family's request: "this is science stuff, go big". One dark set of colors only.

- Colors are CSS variables at the top of the style block. Change colors there, not on single rules. Keep text contrast at 4.5:1 or better. The four bright ones, `--A`, `--T`, `--G` and `--C`, are the base-pair colors: the helix uses them, the rows take them in turn (`--c`), and the prizes borrow them.
- Behind everything is a faint lattice and a red glow from the top, on a layer that stays put while the page scrolls.
- The header has the title with the version beside it, the helix, the score, a "Today" button, "Jump to date", and a strip of five days: the day before the one being looked at, that day, and the three after. A dot on a day still to come means something is already set for it.
- Rows are a tick box with the words beside it (click either to tick) and a small "Edit" button that opens the sheet for changing, skipping, stopping or deleting.
- Tick boxes are 24px inside a row at least 46px tall. Keep every tap target at least 44px tall, except the small Edit buttons.
- Every drawing (the helix, the lattice, the test tube, flask, atom and light bulb) is a plain drawing of our own. Do not add logos or artwork from any company.
- `prefers-reduced-motion` turns all movement off: the helix stands still in its wave shape, and there are no bubbles. Keep it that way for anything new that moves.
- The "Family HQ" button (`a.home`) stays at the top left and the sync pill at the top right.
- Check at 320px wide and up, and on a wide screen. Nothing should scroll sideways.

## The score

`score(got, total)` is called by `render()` with the boxes ticked and the boxes in all on the day being looked at (tasks and routines together). Everything below is set there.

- **The helix** (`#dna`, built by `helix(box, n)`). 24 rungs, 12 to a turn. Each rung is a base pair: two dots and the bar between them, in one of four color pairs. The style sheet does the turning: every dot goes once round (`@keyframes orbit`), the bar follows (`twist`), and the two strands, drawn once as waves, slide left one turn in the same time (`slide`), so everything stays joined up. A rung that has been earned gets the class `lit`, from the left, one for every twenty-fourth of the day's work, and the bright strands are uncovered as far as the lit rungs go (`--lit`). With everything done it turns faster and glows. A day with nothing on it shows it whole. It rests while it is off the screen.
- **The readout** (`#read`): the percent in green instrument digits, with how many are left under it. The percent is rounded down, so it says 100% only when every box is ticked; then it turns gold.
- **The bar** (`#fill`) with **four prizes** (`.mile`: test tube, flask, atom and light bulb at 25, 50, 75 and 100) that light up and hop when reached. The script sets `--p` (0 to 1) on `#wrap` so the bar's colors stay in place as it fills.
- **Two lines of words**: `#prog-text` ("3 of 12 done") and a cheer from `cheerFor()`.
- **A small bar** (`#mini`) stays at the top of the screen once the big score has scrolled away.
- **Fizz**: bubbles fly out of a box when it is ticked (`burst()`), and the box hops.
- **The party** (`#party`). When the last box is ticked on this device, the whole screen shows a big helix, "100%", "Eureka!" and rising bubbles, until "Back to the lab", a tap outside it or Escape. It shows only for a tick made on this device. A page that loads at 100%, or a last tick that arrives from another device, lights up without the party.

## Check before publishing

Use a made-up list and a stand-in for the web app. With today set to a known day:

1. A one-off for today shows today; unfinished, it shows tomorrow labelled "From ..."; it does not show on tomorrow's page while it is still today.
2. A one-off for a later day does not show today.
3. A repeat every 7 days shows on its day and 7 days later. Finishing the first one a day late leaves the second on the same day.
4. A daily routine ticked today is unticked tomorrow and still ticked when you go back.
5. A tick reaches the stand-in in one call, and a reload sends nothing.
6. Two pages on one stand-in: ticks made on both at the same moment all survive, and both pages end up the same.
7. With the stand-in off: the tick stays, the pill says "Not synced", a reload keeps the tick, and it is sent when the stand-in is back. No pop-up at any point.
8. Set the computer to another time zone: "today" is still New York's date.
9. No errors in the console, and no request to any site except the web app.
10. Tick boxes one at a time: the percent, the number left, the bar, the prizes and the helix follow. The last tick opens the party. Scroll down and the small score shows at the top.

## Don'ts

- Don't put anyone's real list in this repository (see the top).
- Don't try things out on the live page: it is connected to the real list.
- Don't add tracking, analytics, outside scripts or web fonts. The page makes no request except to the web app.
- Don't make the page depend on a build step. It is one file on purpose.
- Don't change what an existing saved field means. Browsers and the Sheet already hold entries in this format.
- Don't add a question, a pop-up or a pause to sync. Changes from two devices are folded together instead.
