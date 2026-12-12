# NASA TechPort: where NASA's technology projects go

Five interactive charts of the 16,897 projects in an export from NASA's TechPort database, made with Python, pandas and Plotly. They show which programs run the most projects, which technology areas they cover, and when each project was last updated (2018 to 2024).

## The charts

| File | What it shows |
|---|---|
| [`viz1_treemap.html`](viz1_treemap.html) | Projects by program, then by technology area |
| [`viz2_temporal_bar.html`](viz2_temporal_bar.html) | Projects by the year they were last updated, for the 10 largest technology areas |
| [`viz3_sunburst.html`](viz3_sunburst.html) | Projects by technology area, then by program |
| [`viz4_heatmap.html`](viz4_heatmap.html) | Where programs and technology areas overlap, and where they don't |
| [`viz5_ranked_programs.html`](viz5_ranked_programs.html) | The 20 programs with the most projects |

GitHub shows these files as code. Download one and open it in a browser to use it.

## Good to know

- The charts count projects, not money. The export has no budget figures.
- The time chart uses each project's last update, not its start date, so it says more about record keeping than about when the work began.

## Run it yourself

The analysis is in the [notebook](NASA%20TechPort%3A%20Visualizing%20NASA%27s%20Technology%20Development%20Portfolio.ipynb). You need `pandas`, `numpy` and `plotly`, plus a TechPort export saved as `NASA_TechPort.csv` next to it. The data file isn't included here.
