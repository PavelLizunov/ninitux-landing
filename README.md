# ninitux-landing

Landing page of [VPNRouter](https://github.com/PavelLizunov/VPNRouter).

`main` is the default branch, but it holds only the historical single-file page
(`index.html`, `media/`, icons). It is kept for reference and is **not** the
source of the live site.

## Current line

- Live site: <https://ninitux.com>
- Site sources: [`fix/current-help-guides`](https://github.com/PavelLizunov/ninitux-landing/tree/fix/current-help-guides) — a Next.js app built as the production Docker image.
- Sources, development, browser checks, guide frames and deployment/rollback:
  [README.md on that branch](https://github.com/PavelLizunov/ninitux-landing/blob/fix/current-help-guides/README.md)
- Deployment record (production hosts, images, previous versions):
  [OMARCHY-DELIVERY-2026-11-01.md](https://github.com/PavelLizunov/ninitux-landing/blob/fix/current-help-guides/OMARCHY-DELIVERY-2026-11-01.md)

The last commit on that branch checked by CI is
`fb99dc244094e045c0ebad009567ae938efa2a52`; the files deployed to production
correspond to `9b41082f95457516cfcc61bbcf7bb66a537daae3` (only its deployment
notes came later). CI for `main` only validates this static page with
`scripts/check_site.py`.

Changes to the site belong on `fix/current-help-guides`, not in `index.html` on
`main`.
