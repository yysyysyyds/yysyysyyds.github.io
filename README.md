# Mathematics Research Portfolio

Bilingual Quarto academic website: https://yysyysyyds.github.io/

## Local preview

Install Quarto: https://quarto.org/docs/get-started/

From the repository directory, run:

```bash
quarto check
quarto preview
```

To render the complete site:

```bash
quarto render
```

The rendered website is written to `docs/`.

## GitHub Pages deployment

This repository is the user-site repository `yysyysyyds.github.io`. The workflow at `.github/workflows/publish.yml` renders the Quarto website and deploys the `docs/` artifact whenever changes are pushed to `main`.

In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The first deployment will run after the workflow is committed and Pages is configured.

Website: https://yysyysyyds.github.io/

## Content and attribution policy

- **Publications:** formally published or officially accepted work only.
- **Preprints / Working Papers:** complete manuscripts with status clearly labelled.
- **Technical Notes:** proof reconstructions, derivations, and technical reports; cite sources and distinguish exposition from original contributions.
- **Mathematical Notes:** learning notes and expository material.

Do not publish confidential drafts, collaborators' unpublished work, or material that has not been cleared for public release. Personal details in the CV are placeholders and must be verified before publishing.

The existing `ode.pdf` file has been preserved and linked from the homepages.
