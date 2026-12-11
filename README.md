# NBA Shot Charts

A GitHub Pages project directory for basketball-stats projects. It currently links to the NBA Shot Charts project at [`/nba-shot-charts/shot-chart-explorer.html`](./nba-shot-charts/shot-chart-explorer.html).

The NBA Shot Charts page is for [basketball-stats/py_nba_shot_charts](https://github.com/basketball-stats/py_nba_shot_charts). The page displays the project's published example charts and provides browser controls for every parameter defined in its notebook:

- `YEAR` (blank means the notebook's current-season default)
- `TEAM1` and `TEAM2`
- `SINGLE_PLAYER_CHART` and `PLAYER_NAME_STR`
- `DO_SINGLE_GAME` and `gamedate`
- `GRIDSIZE`
- `OUTPUT_FOLDER`

The settings can be saved into a shareable URL or downloaded as JSON. The page links directly to the source repository and chart notebook.

## Important: chart generation

GitHub Pages serves static files; it cannot execute the Python `nba_api` code or retrieve custom NBA shot data on behalf of a visitor. Consequently, this site displays the repository's committed example images, while its controls prepare settings for running the Python notebook. To generate a chart for custom settings, open `nba_charts.ipynb` in an environment that can run Python and access the NBA stats API, then apply the downloaded settings.

## Publish

The repository is `basketball-stats/basketball-stats.github.io`. GitHub Pages serves the project directory at `https://basketball-stats.github.io/`, with NBA Shot Charts at `https://basketball-stats.github.io/nba-shot-charts/shot-chart-explorer.html`. In repository settings, ensure Pages is configured to deploy from the `main` branch and `/ (root)`.
