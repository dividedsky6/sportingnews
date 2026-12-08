# Conference Basketball Briefs

Weekly commissioner-level briefs on Pac-12, ACC and Mountain West men's and women's basketball, served with GitHub Pages from the `main` branch, root folder.

## Layout

- `index.html`: the home page. It reads `editions.json` and shows the latest edition with its six-league scoreboard, plus the full list of editions.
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

`leagues` lists all six leagues, sorted by `pct` from highest to lowest. `prev` is the previous edition's win %, and `ranked` is the number of AP Top 25 teams across all six leagues.

6. Commit to `main` with the message `Brief: week of <date>` and push.

## Preview locally

Run `python3 -m http.server` in this folder and open http://localhost:8000. Opening the files directly from disk won't work, because the pages load their data with `fetch`.
