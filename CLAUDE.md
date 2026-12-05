# ishannegi.com — handover notes

Personal website of Ishan Negi, built as a record store. Static site, no build step, hosted on GitHub Pages from `main` (root). Custom domain in `CNAME`.

## Files
- `index.html` — the whole site: HTML, CSS and vanilla JS in one file. Content lives in the `RECORDS` and `PICKS` arrays near the top of the script.
- `covers/` — the four record covers (EXIF/GPS stripped).
- `media/interests`, `media/books`, `media/albums`, `media/apps`, `media/music` — gallery images, app screenshots and the looping record music (Pixabay licence, no attribution needed).
- `og.jpg` — 1200×630 link-preview image. `404.html` — not-found page.

## Rules the owner has set
- **Staff Picks** is ONE section: a cork board (`#staff-picks`, `.board`) holding "Reading" (`PICKS`, shown as a mixtape J-card: Side A = 5 newest, Side B = the rest; the spine shows the current month automatically) and "Albums on rotation" (`ROTATION` array: title, artist, Spotify id, vinyl colour, optional label colour; covers saved as `media/albums/{spotifyId}.jpg`, 480px). The albums sit in a cardboard crate: the front sleeve has its coloured vinyl pulled up behind it, and tapping it sends it to the back (taps are queued, never dropped; order is the array order). Keep them together. `PICKS` is always exactly 10 articles: new ones go on top, the oldest drop off the bottom.
- **Fuel** figure is "$450M+" everywhere.
- The **desktop liner-notes box must be exactly the turntable's height**. Fit content by compacting, never by growing the box.
- The **shelf never shifts** when a record is picked; the playing record gets a "Now playing" tab and the others dim.
- Music is **muted by default**; visitors unmute via the turntable's VOL knob, the quiet "Play with sound" link in the notes, or the header button (all kept in sync). Keep the sound control subtle. Never show artist/song credits for the music.
- Key Projects tracks carry hover labels (`tag`): 1–3 "Strategic Initiatives", 4–9 "Partnerships and Business Development".
- Background: **"Open shop"**: a dimmed, blurred photo of a record shop (`media/bg/store.jpg` for desktop, `store-sm.jpg` for phones; Anastasia Saldatava on Unsplash, Unsplash licence). Text directly on the photo is cream/gold; physical objects keep their own surfaces. Enabled by `data-bg="open"` on `<html>`.
- Look is final: **"Listening Booth"** (cork walls, teak shelf, lamp-orange labels, oxblood accents; Rammetto One / Barlow Semi Condensed (body, base 17px; replaced Nunito Sans on 2026-12-03 after reviews said it looked "too AI") / Courier Prime / Kalam). The turntable is modelled on a walnut-and-black all-in-one deck.
- Strip EXIF/GPS from any photo before adding it.
- Track lists show **no numbers**. The Work record is titled "Work / Education": Side A (jobs) and Side B (education: IIM Bangalore MBA 2014–16, SRCC B.Com (H) 2011–14), each with a small `side` label; entries show years (`yr`) and, for degrees, a small `deg` label instead of numbers, newest first; on phones Work is one column, the other records a two-column grid (no sideways scrolling).
- About Me sits on the deck (not playing) when the page opens. Deep links: `#about`, `#work`, `#greatest-hits`, `#interests`.

- **New arrivals · "Now showing"**: the side projects (Ninety, Music Radar, Morning Servo) are gig posters (`.posters`): small genre line, big name, one-colour screenshot (full colour on hover), the full original description, schedule + "Built by Ishan", and one ticket-stub CTA ("Admit one · Free" + "Open <name> ↗"). No repeated tear-off tabs.

## Visitor stats
GoatCounter (code `ishannegi`, dashboard https://ishannegi.goatcounter.com), no cookies. Script tag in `<head>`; custom events via `track(path, title)`: `play/<record>`, `track/<record>/<title>`, `sound/on`, `contact/<linkedin|x|email|copy-email>`, `single/…`, `reading/…`, `album/…`. Localhost visits aren't counted.

## Changing the site
Edit `index.html`, check it on desktop and an iPhone-sized viewport, then commit and push to `main`. Pages redeploys in about a minute. Keep these notes up to date in the same commit as any product change.
