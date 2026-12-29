# Caseboard

Static QA case register dashboard for GitHub Pages.

## Publish

In repository Settings > Pages, choose Deploy from a branch, main, / (root), and Save.

## Files

- index.html: dashboard, loads cases.json automatically.
- cases.json: full case register, included at the owner's request.
- .nojekyll: serves the static site directly.

## Data visibility

The JSON contains the case records, including customer references and contact information from the supplied register. Anyone able to access the published static site can download cases.json. This dashboard has no authentication.

## Updates

Replace cases.json with a register containing a cases array. Reload the site to fetch the updated data. Import register can load another local JSON file for the current browser session.
