# Update the GitHub portfolio

This guide is in English. The existing filename is retained so the update replaces the previous guide.

1. Extract the update ZIP.
2. Open your local `3PLs_Performance_Analysis` repository folder using GitHub Desktop's **Show in Explorer**.
3. Copy the contents of `github_update_english` directly into the repository folder. Replace files with matching names. `index.html` and `README.md` must be at the repository root.
4. The old images `carrier-comparison.png`, `late-delivery-by-route.png` and `pickup-performance.png` can be removed from the local `images` folder. The revised README uses `overview.png` and `service-performance.png`.
5. In GitHub Desktop, review the changes and commit with `Update Excel analysis and English interactive presentation`.
6. Click **Push origin**.
7. Wait for the GitHub Pages deployment to succeed in the repository's Actions tab.
8. Open the live presentation and check slide navigation, route filters, CSV export and the workbook download link.

The workbook is larger than the browser upload limit. Use GitHub Desktop for this update.

## Existing Pages configuration

Use **Settings → Pages → Deploy from a branch → main → /(root)** if the repository is not already configured this way.

The public presentation address is:

[Open the presentation](https://chithienchungiscoming.github.io/3PLs_Performance_Analysis/)

The HTML workbook link uses `3pl_performance_analysis.xlsx`. Keep this filename alongside `index.html`.

## Offline use

Open `index.html` in a browser. Charts and navigation work without an internet connection. Keep the workbook in the same folder for the download link to work locally.
