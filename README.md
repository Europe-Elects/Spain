# Spain election maps

Embeddable maps in the style of the Bulgaria pages (same `assets/`, plus `assets/es-map.js` for the Spain tabs, shapes and Canaries inset). No build step; serve
locally with `python3 -m http.server 8000` (fetch() fails on file://).

Five embeds. Each has 2023 / 2026 buttons (`?year=` picks one), except the swing map,
which is 2026 against 2023 only. Before polls close on 29 November (20:00 Madrid) the pages
open on 2023, after that on 2026. 2026 reads only the live maps file and stays empty, with a
note, until it exists; 2023 reads the demo files.


- `seats-map.html` — seats by constituency, with tabs for the Deputies (Congress, 52
  constituencies, the default) and the Senate (59): one dot per seat, plus the national seat
  bar. `?house=senate` opens the Senate tab.
- `results-map.html` — Congress vote share, with tabs for region (19), province (52) and
  municipality (8,131); tap a party to shade by its share. `?level=` picks the opening tab.
- `turnout-map.html` — turnout at 14:00, 18:00 and the close of polls, with tabs for region
  and province, as a level or as the change against the previous election.
- `swing-map.html` — change in each party's Congress vote share against the previous
  election, by region. Default view: each region in the colour of its biggest gainer; tap a
  party for its own swing (grey = lost, colour = gained, full at 10 points).
- `hemicycle.html` — Congress seats (350) as a hemicycle, parties seated left to right, with
  the majority line and each party's seat change.

The seats map and the hemicycle read the client seats file (`DATA_URL` at the top of each script); now
the 2023 demo `spain_2023_seats_demo.json`, built by `demo_2023.py` in the private collector
repo.

The vote, swing and turnout pages read one maps file: the live one,
`https://eespainmaps.blob.core.windows.net/maps/spain_2026_maps.json`, once it exists, else the demo
`spain_2023_results_demo.json` (built by `demo_2023_results.py` in the collector repo);
`?data=<file>.json` swaps in another file next to the pages. Once the live file has loaded,
a failed refresh keeps the map as it is instead of falling back to the demo. The live file
is the collector's reduced copy for these maps: Congress and turnout only, uploaded every
5 minutes to its own storage account (`eespainmaps`, container `maps`, anonymous read, CORS for the Europe Elects sites),
and never the client's feed. Each area row: `name`, party shares by key (as in `parties`),
`turnout` (official, with the vote from abroad), `t14`, `t18`, `t20` (resident voters only,
as the ministry reports on the night), optionally `counted_pct`, and for swing `prev`
(previous shares by the same party keys, merged lists already added up) and `prev_t14`,
`prev_t18`, `prev_t20`. Top level: `election` (`DEMO: ...` marks the demo), `parties`,
`national` (same row shape), `regions`, `provinces`, `municipalities`, `prev_election`
(label, e.g. `2023`), `fetched_at`, `counted_pct`. A level that is missing shows an empty
state, and swing and turnout change stay empty without `prev` figures.
- Party names and colours follow Europe Elects: `assets/es-parties.js` maps the ministry's
  abbreviations to the Europe Elects name and EP group (from the party database via
  PartiesData) and colours parties by EP group as the poll charts do; two groups are
  shown striped.
- `geo/` — shapes from es-atlas (IGN): `congress.geojson` (provinces), `senate.geojson`,
  `regions.geojson` (merged from provinces, keyed by the ministry's region codes),
  `municipalities.geojson`; Canaries moved into an inset. Rebuild with `tools/build.js` (needs `npm i es-atlas
  topojson-client`); `tools/islands.json` maps each Senate island constituency to its
  municipalities, from the ministry's nomenclator; `tools/regions.json` maps provinces to regions.

## Election night dashboard (for WordPress)

- `election-night.html` — one dashboard with everything: stat tiles (three largest lists, turnout),
  lower-house projection/results with the hemicycle, the four maps (seats, vote, turnout, swing),
  vote share and seats at every election since 1989 (stacked bars at the real election dates),
  turnout, and seats by constituency. Panels load as they scroll into view; the page reports its
  height so the WordPress frame fits it. Every embedded page takes `?embed=1` (hides its own title;
  the panel has one). Other parameters (e.g. `?year=2023`) are passed on to every panel.
- In WordPress, a Custom HTML block. The wrapper makes the post wider than the theme's text column
  (up to 1400 px):

```html
<div style="width:min(1400px, calc(100vw - 32px)); position:relative; left:50%; transform:translateX(-50%);">
<iframe id="ee-spain-2026" src="https://europe-elects.github.io/Spain/election-night.html"
  style="width:100%;height:2600px;border:0" scrolling="no" title="Spain national parliament election 2026"></iframe>
</div>
<script>
window.addEventListener('message', function (e) {
  var h = e.data && e.data['datawrapper-height'] && e.data['datawrapper-height']['ee-spain-2026'];
  if (h) document.getElementById('ee-spain-2026').style.height = h + 'px';
});
</script>
```

  If the theme still clips it (a sidebar, or `overflow:hidden` on the content), add under Appearance →
  Customize → Additional CSS, with the post's ID (the `postid-…` class on the page's `<body>`):
  `.postid-12345 #secondary { display:none } .postid-12345 .content-area, .postid-12345 .entry-content { max-width:none; width:100%; overflow:visible }`

- `sheet-charts.html?view=` — the charts read from the election-night Google Sheet (published as CSV;
  link and tab ids in `assets/sheet-data.js`): `projection`, `results`, `provinces`, `turnout`,
  `history-votes`, `history-seats`. Party names in the sheet map to Europe Elects names and colours in
  `SHEET_KEYS` there; a new party needs a line. Lists of several parties show a "parties" button that
  lists their members, read from the Europe Elects party database (alliances.csv on the country pages).
- Wording is for an international audience: "national parliament election (lower house)" for Congress,
  "(upper house)" for the Senate.
