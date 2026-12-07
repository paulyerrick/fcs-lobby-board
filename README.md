# Flatirons lobby board

Standalone signage page for the 75" Vibe board in the Lafayette lobby. No Vibe workspace, no
subscription, nothing plugged into the board. The board just runs a browser pointed at this page.

Live: https://paulyerrick.github.io/fcs-lobby-board/

## What's on screen

Three slides, 14 seconds each, then it loops:

1. Welcome plus this campus's service times
2. Welcome Desk invite
3. Live countdown to the next service (days/hours when it's far off, hh:mm:ss on the day)

A clock, today's date, and a service-times strip stay pinned at the bottom the whole time.

Add `?static=1` to freeze on one slide, `?slide=2` to pin a specific one (1-3). Handy for
checking a slide without waiting for the loop.

## Editing content

Everything on screen comes from `content.json`. Edit that file only.

```json
{
  "org": "Flatirons",
  "campus": "Lafayette",
  "footerLine": "flatironschurch.com",
  "slideSeconds": 14,
  "services": [
    { "day": 6, "time": "17:00", "label": "Saturday", "display": "5:00 PM" },
    { "day": 0, "time": "09:00", "label": "Sunday",  "display": "9:00 AM" },
    { "day": 0, "time": "11:00", "label": "Sunday",  "display": "11:00 AM" }
  ],
  "slides": [ ... ]
}
```

- `day`: 0 = Sunday, 6 = Saturday. `time`: 24-hour, feeds the countdown math.
- `display`: what people actually read on screen.
- `slides[].kind`: `times` (service-time cards), `text` (plain message), `countdown` (live timer).
- `slideSeconds`: how long each slide holds.

To publish an edit:

```
cd ~/workspace/02-flatirons/vibe-board-kiosk
git add content.json && git commit -m "update times" && git push
```

Pages rebuilds in about a minute. The board picks it up on its next reload.

## Campus times (as of Dec 7, 2026)

| Campus | Address | Times |
| --- | --- | --- |
| Aurora | 1730 S Buckley Rd, Aurora 80017 | Sun 9 & 11 AM |
| Denver | 2700 S. Downing St., Denver 80210 | Sun 9, 11 AM & 5:30 PM |
| Lafayette (broadcast) | 355 W South Boulder Road, Lafayette 80026 | Sat 5 PM; Sun 9* & 11 AM |
| Longmont | 1850 Industrial Cr., Longmont 80501 | Sun 9 & 11 AM |
| West | 24887 Genesee Trail Rd., Golden 80401 | Sun 9* & 11 AM |
| Loveland | 5420 N Taft Ave, Loveland 80538 | Sun 9 & 11 AM |
| Online | flatironschurch.com | Sun 9 AM |

*ASL interpreted. The page ships with Lafayette. Swap the `services` block for the campus this
board actually serves.

## Board setup (Fully Kiosk Browser)

One-time, on the board itself:

1. Settings > Advanced > Developer: enable **Android (Beta)** and **Allow installs from Google
   Play Store**, then power cycle.
2. Open the Play Store, sign in with a personal Google account, install **Fully Kiosk Browser**.
3. In Fully Kiosk: set the Start URL to the live URL above, turn on **Launch on boot**, and set
   the Web Content settings to allow JavaScript.
4. In Remote Administration: enable **Remote Admin**, port **2323**, set a password. That gives
   you reload, change URL, and screenshots from any machine on the staff network:
   `http://10.40.23.32:2323`.
5. Display settings: screen always on, no screensaver, hide the status bar.

`?static=1&slide=N` is the fastest way to confirm the board is showing what you expect after a
change.

## Notes

- The page is one file with no external assets. It falls back to built-in defaults if
  `content.json` can't be fetched, so a network hiccup leaves the screen readable, never blank.
- A VibeOS update can switch the Android container off. If the board ever boots back to the Vibe
  home screen, re-enable those two Developer toggles and relaunch Fully Kiosk.
- The Vibe launcher shows for a few seconds at boot before Fully Kiosk grabs the screen. That's
  the one cosmetic cost of not enrolling the board in a workspace.
