# Planet Crafter Eggs, Larvae & Biomass Multiplier Finder

Static page. Unofficial fan tool, not affiliated with the developers.

## What it does

Lets a player search and filter Planet Crafter's 55 butterfly larvae, fish
eggs, frog eggs and other incubator items by name, section, content pack
(Base Game / Free Update) and world, sorted by biomass multiplier.

## Source

Data parsed from `../source.html`, a snapshot of
https://bloxodes.com/wiki/planet-crafter/wildlife fetched 2026-12-17.
Single source; verify in game before relying on it.

Two items (Bee larva, Silkworm) carry no Biomass Multiplier field in the
source at all. One item (Lucia butterfly larva) carries the field but the
source shows a dash ("-") instead of a percentage, meaning none is listed.
All three are recorded as `null` rather than guessed.

Several "How to Get It" descriptions are truncated by the source behind a
"Read more" control; these are kept verbatim and flagged in the UI and data
(`howToGetItTruncated: true`) rather than invented or completed.

## Files

- `index.html` - the page
- `data.js` - parsed data + fetch metadata (`PC_EGGS_DATA`, `PC_EGGS_META`)
- `test.js` - known-answer tests, run with `node test.js`

## Running

Serve the directory with any static file server, e.g.:

```
python3 -I -m http.server 8000
```

Then open `http://localhost:8000/index.html`.
