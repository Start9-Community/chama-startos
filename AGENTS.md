# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **The application is the `chama/` submodule, from <https://github.com/jesuspirate/chama>, and is
  never edited here.** Fixes go upstream and this repo moves the pin once they are tagged; a fix
  upstream hasn't taken goes in a `patches/` directory applied in the `Dockerfile` (see
  [electrs-startos](https://github.com/Start9-Community/electrs-startos)), never as copied-in
  source. `Start9-Community/chama` is archived: never fetch it, merge it, or read a version off it.
  The `.dockerignore` prunes the submodule too, so anything the Vite build or the Rust bridge
  needs must stay out of it.
- **`startos/utils.ts`'s `clients`, `startos/nginx.conf` and `startos/entrypoint.sh` carry the same
  UI and bridge ports** — change all three together. Never rename `client-one` /
  `client-one-host` or move port 8080, bridge port 8787 or `/data/client-1`: they hold the
  existing browser origin and native wallet.
- **Keep the entrypoint's zombie check and the hour-long `proxy_send_timeout` on the invoice
  path.** Without the first a natively-aborted bridge looks alive; without the second nginx
  ends an unpaid invoice's long poll with a 504 the client reads as a rejected payment.
- **`icon.png` is a 512×512 downscale of the application's `src-tauri/icons/icon.png`**, kept
  small because the icon is embedded in every registry index. Regenerate with:
  `convert chama/src-tauri/icons/icon.png -filter Lanczos -resize 512x512 -strip -quality 95 icon.png`
