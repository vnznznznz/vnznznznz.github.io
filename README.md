# vnznznznz.github.io

Web pages for Night Courier, served by GitHub Pages:

- [`night-courier/`](https://vnznznznz.github.io/night-courier/) – help and contact (also the App
  Store Support URL and Google Play's account deletion page)
- [`night-courier/privacy-policy.de.html`](https://vnznznznz.github.io/night-courier/privacy-policy.de.html)
  – privacy policy (German, binding)
- [`night-courier/privacy-policy.en.html`](https://vnznznznz.github.io/night-courier/privacy-policy.en.html)
  – privacy policy (English translation)
- `night-courier/app/` – the app itself, to be used in a browser. Only the operator tries it out so
  far; it is not meant for anyone else yet, and nothing links to it
- `404.html` – what GitHub shows for every address without a file. Below `night-courier/app/` it is
  the app, which opens the screen the address is for; anywhere else it says that nothing is there

## Changing the pages

Never edit the HTML here. The text lives in `docs/store/` of the Night Courier app repository
(`privacy-policy.de.md`, `privacy-policy.en.md`, `support-page.md`), with placeholders for the
operator's details. Change it there, then rebuild from a checkout of the app repository, with this
repository checked out next to it, and with today's date if the policy changed. Put in the
operator's name, postal address and email address as section 1 of the published privacy policy
gives them; they are not repeated here.

```bash
OPERATOR_NAME='…' \
OPERATOR_ADDRESS_DE='…, Schweiz' \
OPERATOR_ADDRESS_EN='…, Switzerland' \
CONTACT_EMAIL='…' \
EFFECTIVE_DATE=YYYY-MM-DD \
LAUNCH_STATE=before-launch \
SITE_URL=https://vnznznznz.github.io/night-courier/ \
npm run build:pages -- --out ../vnznznznz.github.io
```

`LAUNCH_STATE=before-launch` puts a notice at the top of every page that Night Courier has not
started and that until then only the operator tries it out. Build with `LAUNCH_STATE=live` (and
`DPA_SINCE`, the date from which the processing agreement with Supabase demonstrably applies) only as
the app repository's `docs/GO-LIVE.md`, "Where the web pages live", says.

Then commit and push here; GitHub publishes within a minute or two. `.nojekyll` makes GitHub serve
the files as they are, with no theme and nothing loaded from elsewhere, as the privacy policy
promises.

## Changing the app

`night-courier/app/` and `404.html` are made by the app repository too, by one command that replaces
both and touches nothing else here. The two values from Supabase are the public ones; how to get
them, when to open or close sign-up, and how to take the app down again is in that repository's
`docs/GO-LIVE.md`, "The browser version".

```bash
EXPO_PUBLIC_SUPABASE_URL='https://….supabase.co' \
EXPO_PUBLIC_SUPABASE_ANON_KEY='sb_publishable_…' \
EXPO_PUBLIC_CONTACT_URL=https://vnznznznz.github.io/night-courier/ \
EXPO_PUBLIC_PRIVACY_POLICY_URL=https://vnznznznz.github.io/night-courier/privacy-policy.de.html \
npm run build:web-app -- --out ../vnznznznz.github.io
```

Whoever is signed in to the app has their sign-in in the storage the browser keeps for this whole
address. So nothing goes onto this site that runs scripts of its own or loads any from elsewhere.
