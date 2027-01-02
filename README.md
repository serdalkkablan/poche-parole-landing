# Poche Parole landing page

The landing page for Poche Parole, a free Italian reader for Android.

**Live site:** https://serdalkkablan.github.io/poche-parole-landing/

![Poche Parole landing page](screenshot.svg)

This repository holds the landing page, keyword pages and privacy policy,
served by GitHub Pages from the `main` branch.

- Live site: https://serdalkkablan.github.io/poche-parole-landing/
- Privacy policy (the URL used in the app and the Play listing):
  https://serdalkkablan.github.io/poche-parole-landing/privacy.html
- Support: pocheparole.communication@gmail.com

## How it deploys

There is no build step. GitHub Pages publishes the static HTML in this
repository as-is, so a push to `main` is the deploy. Give Pages a minute
or two after pushing, then check the live page, not only the source.

Pages: `index.html` (landing), `privacy.html`, and the keyword pages
`italian-reader-app/`, `read-italian-with-english-translation/`,
`italian-epub-reader-with-translation/`,
`learn-italian-by-reading-news/` and
`free-italian-app-no-subscription/`. `sitemap.xml` and `robots.txt`
list them for search engines; update the sitemap when a page is added
or removed.

## Do not break

- `privacy.html` is the public privacy policy. Keep its URL stable and
  keep its claims in step with the app, the Play listing and Data
  Safety: free to read, first 7 days ad-free, reading always ad-free,
  then at most one interstitial ad a day or up to two banners a day,
  optional one-time Remove ads purchase, no account, anonymous usage
  counter, dictionary/translation lookups and news fetching leave the
  phone.
- News copy: categories plus Read now opening the full text in the
  reader, source shown in the reader. Never go back to headline-only
  or tap-through-to-the-publisher wording.
- Listening uses the phone's Italian text-to-speech voice. Do not
  claim a downloadable or on-device natural voice.
- Tester and support mailto links go to pocheparole.communication@gmail.com.
- On launch day, swap the tester call to action for the Google Play
  link on the landing page and keyword pages.
