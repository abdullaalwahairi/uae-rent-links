# uae-rent-links

Static redirect page for shared listing links of the UAE Rent Android app.

`https://abdullaalwahairi.github.io/uae-rent-links/?id=<listing-id>`

- On Android it forwards to `intent://property/<id>#Intent;scheme=uaerent;package=ae.aqar.aqar_uae;end`,
  which opens the listing in the installed app (`uaerent://property/<id>`).
- Elsewhere it shows a button with the `uaerent://property/<id>` link and a note to install the app.
- The id must match `^[A-Za-z0-9-]{1,64}$`; anything else shows "رابط غير صالح" (invalid link).

Only static files (HTML + `.nojekyll`). No app code, keys, or APKs are published here.
