# bellirion.com

The presentation page for [bellirion.com](https://bellirion.com): one static
HTML file, no build step. GitHub Pages serves it from `main:/`. Everything a
visitor needs is in the HTML except one script that plays the board and the
self-hosted wordmark font; the analytics script is the only other request.

The game itself is not here. It lives at
[app.bellirion.com](https://app.bellirion.com), in its own repository; this page
only introduces it and links to it, to the terms and to the privacy policy.

## Languages

The page ships both languages in the HTML and a dozen lines of inline script pick
one from `navigator.languages` before the first paint, setting `<html lang>` at
the same time. Nothing is fetched, nothing is stored, and a browser without
JavaScript gets the English text. Adding a third language is a `<span>` per
string and one regex in that script.

## Preview

```sh
python3 -m http.server
```

Then open <http://localhost:8000>. Any static file server works.

## Assets

The mark, the app icon and the social image come from the game repository, so
the page and the app look like the same thing. The wordmark uses Cinzel, under
the SIL Open Font License: `fonts/OFL.txt` travels with the font file.

## Board

The board is the game's own: `landing-board.js` replays a recorded battle
through the game's reducer and draws it with the game's art. It comes from the
game repository, unreviewed here, so copy it whole:

```sh
make -C <game> landing-page
cp <game>/client/public/landing-board.js .
```

The battle it replays is inlined in `index.html` as `#bellirion-battle`, taken
verbatim from `<game>/client/public/landing-battle.json`, so it costs no
request. The `<svg>` in the HTML is the same board as a still: it is what a
visitor sees without JavaScript or with reduced motion turned on, so it must
stay in the markup, inside the `<a class="board">`. Regenerating the still is
`make -C <game> landing-board`, and its viewBox sets the `aspect-ratio` in
`.board`, which reserves the box before the script runs.

## Analytics

Umami, self-hosted at <https://umami.glenan.quimerch.com>, behind Authelia,
counts visits and what visitors do with them: the board, the "Play now" button
and the beta button each carry a named event, stamped with the language the
visitor read and whether the board animated for them. `index.html` holds the
website id and those event names.

It sets no cookie and stores nothing on the device, so the page needs no consent
banner.

Umami drops bot user agents, which includes headless Chrome. Check the events
from a browser that is not headless, against the deployed page: a local or
headless run reaches `/api/send`, gets a 200, and records nothing.

## DNS

GitHub Pages answers on the apex through four fixed addresses, and on `www` as a
CNAME, which redirects to the apex:

```text
A     @    185.199.108.153
A     @    185.199.109.153
A     @    185.199.110.153
A     @    185.199.111.153
AAAA  @    2606:50c0:8000::153
AAAA  @    2606:50c0:8001::153
AAAA  @    2606:50c0:8002::153
AAAA  @    2606:50c0:8003::153
CNAME www  ewenquim.github.io.
```

The apex cannot be a CNAME, which is why it needs those fixed addresses rather
than a pointer to the home connection the game runs on. Leave the MX and SPF
records alone: they carry the domain's mail.
