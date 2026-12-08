# VSP Case Monitor — link page

A one-file web page (`index.html`), served by GitHub Pages at **https://sherifsamy0006.github.io/vsp-case-link/**.

## Why it exists

VSP Case Monitor is a desktop app that serves its own page on `127.0.0.1`. Notion does not open `http://127.0.0.1` links from its buttons, so the buttons in the Notion case pages point here instead. This page forwards the click to the app on the same computer.

## How it works

- The button's link carries the action and its details after the `#`, for example `#/<action>?<query>`.
- **On a computer:** the page jumps straight to `http://127.0.0.1:<port>/<action>?<query>`, where VSP Case Monitor answers it, for example by opening or creating the case folder.
- **On a phone:** the page says the button works only on the computer where VSP Case Monitor runs. A "try anyway" link is offered.
- **Link with no action:** the page says the link is incomplete.
- Text is Arabic with an English line under each message.

The page holds no data and sends nothing anywhere. It only reads its own address and redirects to the local app.

## What is in this repo

| File | What |
|---|---|
| `index.html` | The whole page: HTML, style and a small script |
| `README.md` | This page |

## Change it

Edit `index.html`, commit and push to `main`. GitHub Pages rebuilds in about a minute. Then test one Notion button on the PC.

The app itself and its source are private and are not in this repo.
