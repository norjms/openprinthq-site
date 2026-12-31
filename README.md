# openprinthq.com

The product site for [OpenPrintHQ](https://github.com/norjms/openprinthq), served by GitHub Pages at https://openprinthq.com.

## What is where

- `index.html`, `privacy.html` (the privacy policy), `support.html` (the support page), `favicon.svg`: plain files, no
  build step.
- `pictures/`: pages of the demo with its example shop, and the phone app's example shop. They never show a real
  installation.
- `guide/`: makes [openprinthq.com/guide](https://openprinthq.com/guide/) from the chapters in
  [openprinthq](https://github.com/norjms/openprinthq/tree/main/docs). To change a chapter, change it there.

## How it is published

`.github/workflows/publish.yml` puts the plain files and the built guide together and publishes them with GitHub Pages:
on every push to `main`, and within about half an hour after a chapter changes in openprinthq. When a build fails, the
site stays as it was.

To go back to the plain pages alone, without a build:

    gh api -X PUT repos/norjms/openprinthq-site/pages -f build_type=legacy -f 'source[branch]=main' -f 'source[path]=/'
    gh api -X POST repos/norjms/openprinthq-site/pages/builds

Take the Guide link out of `index.html` then. `-f build_type=workflow` and a run of the workflow bring the guide back.

## Licence

Copyright (C) 2026 James Norman. Licensed under the GNU AGPL-3.0 (`LICENSE`).
