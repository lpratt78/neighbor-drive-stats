# Neighbor Drive Stats

A read-only page with the Fastest ever, Average speed and Miles driven cards from the Life360 dashboard in Home Assistant.

- Page: https://lpratt78.github.io/neighbor-drive-stats/
- `stats.json` is refreshed every 15 minutes by `.github/workflows/update-stats.yml`, which copies the stats file that Home Assistant writes every 5 minutes (automation "Family drive stats page"). Only names, colors and the numbers are published. No locations.
- The Home Assistant address lives in the repo secret `HA_STATS_URL`, not in the code.
