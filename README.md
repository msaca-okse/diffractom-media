# diffractom-media

Large media (animations and their posters) for the documentation and README of
[diffractom](https://github.com/msaca-okse/diffractom), served from the release `docs-media` of this repository.
The site: https://msaca-okse.github.io/diffractom/

They live here, not in diffractom, so that they stay out of its git history and out of the Zenodo archive made
for each diffractom release. `docs/media.json` in diffractom lists every file with its sha256; the docs build
downloads the files and checks them. A new or changed file: `gh release upload docs-media FILE --clobber
-R msaca-okse/diffractom-media`, and its sha256 in `docs/media.json`.

License: Apache-2.0, as diffractom.

`readme/` holds the images of the diffractom README as plain files (raw.githubusercontent.com serves them as
image/webp, which PyPI's image proxy accepts); `readme/pypi/` holds smaller copies of the large animations for the
PyPI page.
