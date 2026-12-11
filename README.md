# The Society for Recording the Heritage of Adelaide

This static site has no build step. Open `index.html` in a browser or serve the repository root with any static web server.

## Catalogue records

- Store each record at `records/<site-slug>/<record-slug>.html`. Use the [wool stores record](records/port-adelaide/wool-stores.html) as a starting point.
- Link each record from its site group under [The record](index.html#records). Give each site group an ID such as `site-port-adelaide` so the record can link back to it.
- Give each record a stable catalogue ID, a visible media type, and source and rights information. Indicate when the date, time, or location is uncertain.
- Keep local media in `assets/` and presentation in `styles.css`. Set each map’s pin position in the stylesheet using percentages from the top-left corner of the image. Link the preview to the full map and credit the map provider.
