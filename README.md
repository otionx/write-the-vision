# Write the Vision: public demo

A browser demo of Write the Vision, a private journal for recording visions,
dreams and words, attaching Scripture, praying over them and writing how they
were fulfilled.

This repository holds the web files only. It is a prototype, not a finished
product.

## Using the demo

- It opens without signing in. The Account section in the profile is optional.
- The entries, prayer items and people it starts with are fictional samples.
- Everything you write, and any photo or video you attach, is stored in your
  own browser (local storage and IndexedDB). There is no server. The page's
  content security policy allows requests to this site only, so it cannot send
  your entries anywhere.
- The Share buttons are the one exception, and only when you press them: they
  open WhatsApp, Telegram or X with the text you chose to share.
- Clearing your browser data for this site erases your entries.
- Prayer alarms and the daily prayer pop-up work only while the page is open.

## Bible text

| Translation | Status | Source of permission |
|---|---|---|
| Berean Standard Bible (BSB) | Dedicated to the public domain by its publisher as of 30 April 2023. No attribution is required; a link is appreciated. | https://berean.bible/licensing.htm and https://berean.bible/terms.htm |

The BSB text in `bsb.json` was taken from the open collection at
https://github.com/scrollmapper/bible_databases and converted to one record per
book. Brackets and repeated spaces were removed; nothing else was changed.

No other translation is bundled. For other languages and versions the demo
lists them as not included, and Scripture can still be attached by reference
or typed in by hand.

## Fonts

Geist, by Vercel, under the SIL Open Font License 1.1. The licence text is in
`licenses/Geist-OFL-1.1.txt`.

## Files

- `index.html`: the whole app
- `bsb.json`: Bible text
- `fonts/`: the four Geist weights the app uses
- `manifest.json`, `icon-180.png`, `icon-512.png`: home-screen name and icon
