# deeproot-site (built files only)

Public copy of the built website deeprootsystems.in. The source stays private in `sadaf953/deeproot_systems`.

- Built 2026-12-12 from `origin/main` (f143387), with one change: the "Solar EPC, growing fast" client card removed (possible client leak).
- To publish: create an EMPTY public repo `sadaf953/deeproot-site` on GitHub, then from this folder:
  git remote add origin https://github.com/sadaf953/deeproot-site.git
  git push -u origin main
  Then on GitHub: Settings > Pages > Source "Deploy from a branch", branch `main`, folder `/ (root)`; Custom domain `deeprootsystems.in`; tick Enforce HTTPS once offered.
- To update later: run `npm run build` in the source repo, copy `dist/` here, commit, push.

## brief/ (added 2026-12-13)
`brief/index.html` is the Round 1 client questions form for the medical-stays lead (source: the airbon project). It is
not in the source repo, so **keep `brief/` when you copy a new `dist/` here.** It has `noindex` and is not in the sitemap.
