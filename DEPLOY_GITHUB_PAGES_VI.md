# Deploy and Update the Portfolio

This guide explains how to publish and update the Excel workbook and interactive presentation using GitHub Desktop and GitHub Pages.

## Update the repository

1. Open GitHub Desktop and select `3PLs_Performance_Analysis`.
2. Select **Repository → Show in Explorer** to open the local repository folder.
3. Copy the updated files into this folder and replace files with matching names. Keep `index.html`, `README.md` and `3pl_performance_analysis.xlsx` at the repository root.
4. The current README and presentation do not require an `images` folder. Remove any unused preview images.
5. Review the changes in GitHub Desktop and enter a descriptive commit summary.
6. Click **Commit to main**.
7. If **Pull origin** appears, pull the remote changes and resolve any conflicts before continuing.
8. Click **Push origin**.
9. Open the repository's **Actions** tab and wait for the latest Pages deployment to complete successfully.
10. Open the live presentation and check navigation, route filters, CSV export and the workbook download link.

Use GitHub Desktop to upload the workbook because it exceeds the browser upload limit.

## GitHub Pages configuration

In the repository, open **Settings → Pages** and use:

- **Source:** Deploy from a branch
- **Branch:** main
- **Folder:** /(root)

Keep `.nojekyll` at the repository root.

[Open the live presentation](https://chithienchungiscoming.github.io/3PLs_Performance_Analysis/)

If the previous version still appears after a successful deployment, refresh the page with **Ctrl + F5**.

## File dependencies

The presentation's download link points to `3pl_performance_analysis.xlsx`. Keep this filename alongside `index.html`.

The presentation contains an embedded snapshot of the analysis. Updating the workbook does not automatically update the presentation. Regenerate the HTML and revise the README findings when the results change.

## Offline use

Download `index.html` and open it in a browser. Charts, slide navigation and filters work without an internet connection.

Keep `3pl_performance_analysis.xlsx` in the same folder for the workbook link to work locally.
