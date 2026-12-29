# openprinthq.com

The product site for [OpenPrintHQ](https://github.com/norjms/openprinthq), served by GitHub Pages at https://openprinthq.com.

## How it is published

Plain HTML with no build step: `index.html`, `privacy.html` (the privacy policy), `support.html` (the support page)
`favicon.svg`, and `pictures/`: pages of the demo with its example shop, and the phone app's example shop. They never show
a real installation. GitHub Pages serves the `main` branch from the repository root, with `CNAME` setting the domain,
so a change is live once it is merged to `main`. There is no workflow; Pages' own build publishes it.

## Licence

Copyright (C) 2026 James Norman. Licensed under the GNU AGPL-3.0 (`LICENSE`).
