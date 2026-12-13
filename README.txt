TST Labs website
================

index.html is the complete site. It is fully self-contained: the TST Labs logo, favicon,
poster artwork and the Melto Run demo (levels 1 to 10, looping) are all inside it.
Upload index.html to any HTTPS host (Vercel, Netlify, Cloudflare Pages, GitHub Pages, cPanel).
No build step and no server are needed.

Other files (optional, for reference or reuse)
  assets/logo-dark.png   logo with transparent background, dark ink, for light pages
  assets/logo-light.png  logo with transparent background, white letters, for dark panels
  assets/favicon.png     round badge used as the browser tab icon
  game/index.html        the Melto Run 10-level demo on its own, same file the site embeds

Things you may want to edit in index.html (search for the text)
  play.google.com/store/apps/details?id=com.tstlabs.supermoniorun
      Google Play link (two places: price card and footer). This address was built from the
      app ID in your project. Replace it with your real, live listing address.
  BASE=29
      Base price in rupees. Every other country, including the United States, is converted from it.
  super-monio-run-website2.vercel.app
      Game portal link used by the Play now button and the Game portal row.
  tst-labs-terms-and-conditions.vercel.app
      Policies page used by the Policies row and the footer legal links.
  supermoniorunsupport@gmail.com
      Support email.

Notes
  - Prices: the visitor's country is read from their browser timezone and language. On your
    own domain the page also asks open.er-api.com for the live exchange rate and falls back
    to built-in estimates if that fails.
  - The demo plays levels 1 to 10 and loops back to level 1. Menus and other game modes are
    disabled. Menu music and the intro video are left out of the demo.
  - Google Fonts and the Lenis smooth-scroll script load from the internet; the page still
    works with fallbacks if they are blocked.
