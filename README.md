# Sporting News

Briefs on The CW's sports properties. College basketball is the first section; football, NASCAR, PBA and others will follow.

## College basketball


Weekly commissioner-level briefs on Pac-12, ACC and Mountain West men's and women's basketball, served with GitHub Pages from the `main` branch, root folder.

## Layout

- `index.html`: the Basketball tab (the home page). It reads `editions.json` and shows the latest edition with its six-league scoreboard, the national "Around the Top 25" section, and the archive of every edition.
- Every page has the Basketball / NASCAR / Daily tab bar in its header (fixed to the bottom of the screen on phones). A new sport gets its own folder, its own tab page and a link in that tab bar.
- `editions.json`: one entry per edition, newest first.
- `briefs/_template.html`: the page for one edition. It renders `brief.md` from its own folder.
- `briefs/<YYYY-MM-DD>/`: one folder per edition, holding `index.html` (a copy of the template), `brief.md` and `brief.pdf`.
- `assets/site.css`: shared styles.

## Adding an edition

1. Create `briefs/<YYYY-MM-DD>/` (the Monday date).
2. Copy `briefs/_template.html` into it as `index.html`. Do not edit the copy.
3. Save the brief's text as `brief.md`. It starts with `# Weekly Conference Basketball Brief — Pac-12 · ACC · Mountain West (week of <Mon. D, YYYY>)`, then uses `##` section headings and pipe tables.
4. Save the brief's PDF as `brief.pdf`.
5. Add a new first entry to `editions.json`:

```json
{
  "date": "2026-12-07",
  "label": "Week of Dec. 7, 2026",
  "headline": "One sentence from the Bottom line.",
  "cw_games": 10,
  "cw_window": "Dec. 9-19",
  "ranked": 10,
  "leagues": [
    {"name": "ACC women", "record": "148-45", "pct": 0.767, "prev": 0.813}
  ]
}
```

Add a `top25` object as well; the home page's "Around the Top 25" section is built from it:

```json
"top25": {
  "poll_date": "Dec. 7",
  "men":   {"lead": "One or two sentences on the top of the poll.", "items": [{"k": "Short label", "t": "One or two sentences."}]},
  "women": {"lead": "...", "items": [{"k": "...", "t": "..."}]}
}
```

Use 5-6 items per side: top-10 movement, biggest risers and fallers, notable wins and upsets, unbeatens, players to know, teams in and out, big games this week.

`leagues` lists all six leagues, sorted by `pct` from highest to lowest. `prev` is the previous edition's win %, and `ranked` is the number of AP Top 25 teams across all six leagues.

Never delete or change an earlier edition's folder or its entry in `editions.json`. The site is an archive: each week is added on top.

6. Commit to `main` with the message `Brief: week of <date>` and push.

## NASCAR

- `nascar/index.html`: the NASCAR tab. It features the newest story and lists every story in `nascar/stories.json`, newest first.
- `nascar/stories.json`: one entry per story (slug, date, label, kind, title, headline, facts). The NASCAR tab's top band shows the newest one.
- `nascar/_template.html`: the page for one story. It renders `story.md` from its own folder.
- To add a story: create `nascar/<slug>/`, copy `nascar/_template.html` there as `index.html` unchanged, save the text as `story.md` (H1 title, `##` sections, pipe tables, Sources at the end), and add an entry to `nascar/stories.json`. Never remove earlier stories.

## Daily

- `daily/index.html`: the Daily tab. It features the newest day's CW pre-game notes and lists every day in `daily/notes.json`, newest first.
- `daily/notes.json`: one entry per game day (date, label, title, headline, facts). `date` is the game day, `YYYY-MM-DD`.
- `daily/_template.html`: the page for one day. It renders `notes.md` from its own folder.
- To add a day: create `daily/<YYYY-MM-DD>/` (the game date), copy `daily/_template.html` there as `index.html` unchanged, save the notes as `notes.md` (H1 `# CW Pre-Game Notes — <Weekday, Mon. D, YYYY>`, a one-line summary, `## Corrections to the weekly brief`, one `##` section per game in tip-time order, `## Sources` at the end), and add a new first entry to `daily/notes.json`. Commit to `main` with the message `Daily: <date>`. Never remove earlier days.

## App icon

`assets/icons/` holds the "SN" home-screen icon (NY Irvin on orange #d4511f), the favicons and the Android icons named in `manifest.webmanifest`. Every page links them in its `<head>`.

## Preview locally

Run `python3 -m http.server` in this folder and open http://localhost:8000. Opening the files directly from disk won't work, because the pages load their data with `fetch`.
