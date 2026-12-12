# NASA TechPort: where NASA's technology projects go

Five interactive charts of the 16,897 projects in an export from NASA's TechPort database, made with Python, pandas and Plotly. They show which programs run the most projects, which technology areas they cover, and when each project was last updated (2018 to 2024).

## The charts

| Chart | What it shows |
|---|---|
| [`viz1_treemap.html`](https://guptadhruv-dev.github.io/nasa-techport-charts/viz1_treemap.html) | Projects by program, then by technology area |
| [`viz2_temporal_bar.html`](https://guptadhruv-dev.github.io/nasa-techport-charts/viz2_temporal_bar.html) | Projects by the year they were last updated, for the 10 largest technology areas |
| [`viz3_sunburst.html`](https://guptadhruv-dev.github.io/nasa-techport-charts/viz3_sunburst.html) | Projects by technology area, then by program |
| [`viz4_heatmap.html`](https://guptadhruv-dev.github.io/nasa-techport-charts/viz4_heatmap.html) | Where programs and technology areas overlap, and where they don't |
| [`viz5_ranked_programs.html`](https://guptadhruv-dev.github.io/nasa-techport-charts/viz5_ranked_programs.html) | The 20 programs with the most projects |

Click a file name to open the chart in your browser. They are a few megabytes each, so give them a moment.

## Good to know

- The charts count projects, not money. The export has no budget figures.
- The time chart uses each project's last update, not its start date, so it says more about record keeping than about when the work began.

## Run it yourself

The analysis is in the [`techport_analysis.ipynb`](techport_analysis.ipynb). You need `pandas`, `numpy` and `plotly`, plus a TechPort export saved as `NASA_TechPort.csv` next to it. The data file isn't included here.
