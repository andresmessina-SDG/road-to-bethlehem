# The Road to Bethlehem

A Christmas Bible trivia game for two teams, the Shepherds and the Magi, made
for a projector. Live at
<https://andresmessina-sdg.github.io/road-to-bethlehem/>.

## Updating the page

If `index.html` is replaced with a new version, run:

```bash
python3 tools/localize.py
```

It swaps the Google Fonts link for `fonts/fonts.css` and downloads any font the
new page needs into `fonts/`. Readers' browsers then load the page entirely from
this site. Commit `index.html` with anything new in `fonts/`.
