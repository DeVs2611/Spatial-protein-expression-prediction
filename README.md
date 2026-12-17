# Spatial · Spatial protein expression prediction

[![Visit interactive website](https://img.shields.io/badge/Visit_interactive_website-376348?style=for-the-badge&logo=githubpages&logoColor=white)](https://devs2611.github.io/Spatial-protein-expression-prediction/)

Explore how protein expression varies across tissue samples. The [tissue atlas](https://devs2611.github.io/Spatial-protein-expression-prediction/#atlas) maps 9,921 measurements across four specimens. Switch between CDK4 and cMYC, then open the [model results](https://devs2611.github.io/Spatial-protein-expression-prediction/#results) to compare performance across 38 proteins.

Each atlas view scales its colours independently. Use the measured values for comparisons across specimens. The opening animation illustrates depth and does not represent measured tissue geometry.

This `gh-pages` branch contains the website source and published assets. The [main branch](https://github.com/DeVs2611/Spatial-protein-expression-prediction/tree/main) contains the original research materials.

## Website source

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Case study, navigation and interactive controls |
| [style.css](style.css) | Responsive layout, typography and animation styles |
| [app.js](app.js) | Data loading, interactive charts and expanded views |
| [motion.js](motion.js) | Scrolling, menus, disclosures and code tabs |
| [assets/spatial.json](assets/spatial.json) | Specimen identifiers, grid coordinates and measured CDK4 and cMYC expression |
| [assets/results.json](assets/results.json) | Per-protein results displayed in the results explorer |
| [assets/](assets/) | Saved data and figures from the notebook |
| [scripts/export_site_data.py](scripts/export_site_data.py) | Regenerates website assets from the research files |
| [.nojekyll](.nojekyll) | Allows GitHub Pages to serve the static files directly |

## Preview locally

The website uses plain HTML, CSS and JavaScript. No build step, API keys or model training are required.

```bash
git clone --branch gh-pages --single-branch https://github.com/DeVs2611/Spatial-protein-expression-prediction.git spatial-site
cd spatial-site
python3 -m http.server 4173 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:4173/). Press Ctrl+C to stop the server.

## Refresh the data and figures

This step is optional. The published assets are already in this branch. To regenerate them, run the following command from the website directory to place a copy of `main` alongside it. Skip this step if you already have a research checkout and pass its location to `--research`.

```bash
git clone --branch main --single-branch https://github.com/DeVs2611/Spatial-protein-expression-prediction.git ../spatial-research
```

Download the [University of Warwick expression CSV](https://warwick.ac.uk/fac/sci/dcs/teaching/material/cs909/protein_expression_data.csv) and substitute its local path below. The exporter uses the Python standard library.

```bash
python3 scripts/export_site_data.py --research ../spatial-research --csv /path/to/protein_expression_data.csv
```

The script reads [Notebook.ipynb](https://github.com/DeVs2611/Spatial-protein-expression-prediction/blob/main/Notebook.ipynb), extracts the saved figures and metrics, and rounds the two expression measurements to three decimal places. It checks for 38 distinct proteins and 9,921 spots across specimens A1, B1, C1 and D1.

For Random Forest, the site uses the dedicated evaluation. The notebook’s consolidated summary reused metric variables and contains inconsistent values.

The exporter uses notebook cell positions. If cells move, update the indices before regenerating the figures. Review changes in `assets/` before committing.

## Publish

GitHub Pages serves the root of `gh-pages`. Preview your edits, commit the intended files on this branch and run `git push origin gh-pages`. Changes to `main` alone do not republish the website.

Check the [deployment status](https://github.com/DeVs2611/Spatial-protein-expression-prediction/actions) and verify the [live case study](https://devs2611.github.io/Spatial-protein-expression-prediction/). The public URL is `https://devs2611.github.io/Spatial-protein-expression-prediction/`.
