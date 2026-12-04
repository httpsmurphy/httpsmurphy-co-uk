# httpsmurphy.co.uk

Murphy's public site. Plain HTML, CSS and JS: no build step, nothing to install.

## Pages

| File | What it is |
|---|---|
| `index.html` | Home |
| `setup.html` | What I run: bots, cook groups, servers, proxies, cards (list is `ITEMS` in the file) |
| `cards.html` | Card hit rates for Pokémon Center UK (`CARDS` and `AS_OF` in the file) |
| `drops.html` | Drop history for Pokémon Center and five UK retailers |
| `aco.html` | Murph ACO page |
| `terminal.html` | Old terminal-style version. Not in the menu |

Shared bits: `assets/site.js` (menu, footer, light/dark), `assets/site.css`, `assets/v2.css`.

## Data, updated by hand

- `assets/drops-data.js`: Pokémon Center UK drops. Format is in the first two lines.
- `assets/retail-data.js`: John Lewis, Very, Asda, Hamleys, Miniso.

## Preview

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Going live

Hosted on Cloudflare Pages. A push to `main` is live in about a minute.

Work on `redesign`, check it locally, then merge `redesign` into `main` and push.

This repo is public: no keys, passwords or member details in it.
