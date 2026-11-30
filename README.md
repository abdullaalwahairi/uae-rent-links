# uae-rent-links

Static redirect page for shared listing links of the UAE Rent Android app.

`https://abdullaalwahairi.github.io/uae-rent-links/?id=<listing-id>`

- On Android it forwards to `intent://property/<id>#Intent;scheme=uaerent;package=ae.aqar.aqar_uae;end`,
  which opens the listing in the installed app (`uaerent://property/<id>`).
- Elsewhere it shows a button with the `uaerent://property/<id>` link and a note to install the app.
- The id must match `^[A-Za-z0-9-]{1,64}$`; anything else shows "رابط غير صالح" (invalid link).

The site itself is only static files (HTML + `.nojekyll`); no app code or keys are published here.
The installable APK is attached to this repo's GitHub Releases (see below).

## Download

The page has a "download the app" button pointing to
`https://github.com/abdullaalwahairi/uae-rent-links/releases/latest/download/uae-rent-latest.apk`
(the app source repo is private, so the APK is attached to this repo's releases as `uae-rent-latest.apk`).
If the app isn't installed, Android's intent falls back to this page with `&fallback=1`, which shows the
buttons instead of redirecting again.
