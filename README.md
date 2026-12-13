# Argon (Element 18)

A Windows browser that wants nothing from you.

I installed another certain gas-named "zero-bloat private" browser everyone online swore was perfect. During the honeymoon phase, it really felt like it. A few months later, the same Chromium baggage crept right back in and put me back at square one with a glorified Chevrolet Vega (aka bad).

What's even left?! Every mainstream browser is either stuffed with shiny AI buttons nobody asked for (if you want those, go try Dia or something), bolted-on crypto wallets, or built around some way to make money off you—paid features, sponsored links, ads, or quietly collecting your data like a parasite.

So I made Argon. Named after the noble, invisible gas because it genuinely wants nothing from you and nothing to do with you. Literally couldn't care less what you do or store. Open a page, read it, close it, and enjoy the speed.

> **Open Alpha (α — no relation to the other gas)**
> This is an early alpha. Expect updates, bug fixes, and requested features as people actually use it. If something breaks or a genuinely useful feature is missing, open an Issue.

---

## What's actually in it

- **Connects to 0 servers.** No telemetry, no account login, no background updater pinging home, no "must-read political events" on your new tab page. Unless you type a URL, Argon talks to nobody.
- **Built-in ad blocker.** Ships right inside the browser with around ~85% accuracy against ads and trackers. Not magic, not 100%, but requires 0 setup and adds 0 overhead.
- **Userscripts & Argon Plugins.** Drop plain JavaScript userscripts into `userscripts/` whenever you want to tweak a site, or use the built-in Argon Plugins (video controls, audio tools, reader, dark mode, focus mode, etc.). They stay asleep until you actually use them.
- **Layouts that get out of sight.** Vertical sidebar, horizontal tabs, or collapse the whole thing into a single `38px` bar. Split two pages side by side with `Ctrl+\` (or drag and hold one tab over another), and jump anywhere with `Ctrl+K`.
- **Tiny footprint.** Windows already has a modern web engine installed, so why dump another ~300 MB Chromium build on your drive?

---

## What it doesn't have (and won't)

No "coming soon" roadmap. These are left out on purpose:

- **No Chrome extensions — EVER.** Supporting the Chrome extension store means dragging back the exact heavy bullshit runtime and background workers I built Argon to avoid. Sorry folks. If you need Chrome extensions every day, Argon might not be for you. If you just want ad blocking and userscripts without the slowdown, that's what this is for.
- **No AI, news, or crypto wallets whatsoever.** Imagine wanting to look at cute cats and getting a popup about an AI sidebar going *"Ah! That is the rare Sunda Clouded Leopard species, want to know more?"*
- **No cloud sync or accounts.** Your bookmarks, history, and encrypted password vault stay on your own drive. Nothing is synced to a server because Argon doesn't have one (nor can I afford one).
- **Ad-blocking isn't a 100% miracle.** It catches ~85% quietly and fast. Won't beat a hand-tuned uBlock setup on every corner of the web, and I'd rather just say that upfront.

---

## Download (Windows 10 & 11 x64)

- **Installer (`ArgonSetup.exe`)** — Installs in seconds, no admin prompt, registers cleanly in Default Apps, and uninstalls cleanly.
- **Portable (`Argon_Portable.zip`)** — Want no userdata junk? Unzip it anywhere and run `argon.exe`.

*(Heads up: since this is an unsigned indie alpha exe, Windows SmartScreen will probably complain on first run. Click **More info → Run anyway**.)*

---

## Shortcuts

- `Ctrl+T` / `Ctrl+W` — New / Close tab
- `Ctrl+Shift+N` — Private tab
- `Ctrl+Shift+T` — Reopen closed tab
- `Ctrl+K` — Command Palette
- `Ctrl+\` — Split View (or drag & hold a tab over another tab)
- `Ctrl+B` — Compact Mode
- `Ctrl+L` — URL bar
- `Ctrl+F` — Find in page
- `Ctrl+J` — Downloads
- `Ctrl+,` — Settings & Library
- `F11` / `F12` — Fullscreen / DevTools

---

No ads or marketing budget here—if you like Argon, sharing it with a friend who's sick of bloated browsers genuinely helps a lot.

MIT License.
