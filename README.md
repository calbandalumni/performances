# performances

Public dashboard of Cal Band Alumni RSVPs for basketball performances:
https://calbandalumni.github.io/performances

`index.html` is a single static page. Each time someone opens it, it fetches the
published `Public` tab of the signup sheet (CSV with only the `Instrument` and
`Games` columns) and shows an instrument x game table of RSVP counts.

No names or emails are in this repo or in the published CSV.

## Updating

- **Instrument nicknames:** edit `ALIASES` in `index.html` (e.g. `"phonez": "Alto Sax"`).
  Part numbers like "Trumpet 1" are removed automatically.
- **Cancelled events:** add part of the event's label to `CANCELLED` in `index.html`
  (e.g. `"Dec. 21, 1st NorCal Credit Union 3 & Out"`) to hide its column.
- **New season / new sheet:** replace `CSV_URL` in `index.html` with the new
  Publish-to-web CSV link (File > Share > Publish to web > only the Public tab > CSV).
- Game labels are expected to look like
  `MBB vs. Duke: Wednesday 1/14. Call time 7:15pm @ BRH.` Other formats still
  work but are shown as-is and sorted last.

## Local preview

```
python -m http.server 8765
```

then open http://localhost:8765 (opening the file directly won't load the data).
