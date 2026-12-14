# LAZ-1592 verified screenshots

Throwaway image host for the `## Verified` section of
[Lazarus-Sensors/lazarus-cloud#726](https://github.com/Lazarus-Sensors/lazarus-cloud/pull/726).

Captured from branch head `0f084a0bc954166d9b5f64eb0b113cd35ce31064`
(`carlos/laz-1592-detail-chrome`) on a local, Docker-free harness: the buildless
ES-module SPA served over `http.server` plus Playwright's Chromium, with every
`/ui/*` call stubbed from fixtures.

| file | what it shows |
|---|---|
| 01-cold-link-*.png | cold deep link (`?sel=alert&selId=…`) — Back reads "All results" / "Todos os resultados" |
| 02-grid-origin-*.png | opened from the result grid — Back reads "Back to grid view" / "Voltar à grade" |
| 03-tab-order-focus-back.png | focus ring on the Back control after tabbing from the top of the page |
| 03b-tab-order-after-34.png | state after 34 Tab presses; none landed inside `#map` |
| 04-sidebar-*.png | detail sidebar, dark and light: section titles, meta labels, status fact |
| 04b-fullpage-*.png | same, whole viewport |
| 05-coords-line-*.png | detection detail: the coordinates line in the Details voice, severity plates |
