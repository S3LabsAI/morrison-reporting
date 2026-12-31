# Morrison Reporting

Static site for **The Michael Morrison Insurance Agency**, on the GOAL brand system.

## Structure

- `index.html`: the Reactivation Plan (first run results, restart setup, lead handling, targets and 90-day timeline). It is one self-contained page.
- `assets/`: GOAL logo marks
- `vercel.json`: static hosting configuration. Old `/reports/...` links redirect to the plan.
- `.vercelignore`: files that stay out of the deployed site

The earlier performance reviews are in the git history, up to commit `a724220`.

## Deployment

This is a zero-build static site deployed on [Vercel](https://vercel.com). No framework or build
step is required: Vercel serves the files directly from the repository root per `vercel.json`.

Pushes to the connected branch deploy automatically. To deploy from the CLI:

```bash
vercel --prod
```

## Local preview

Open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
