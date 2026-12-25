# populous-web

Static mirror of https://populous-new-dawn.webtorrent.workers.dev/
(Populous: New Dawn), captured 2026-12-26 (Asia/Shanghai) at the
repository owner's request, who confirmed they hold the rights /
author permission for this copy.

Contents: the page HTML plus every same-origin static resource
referenced from its HTML/CSS/JS — Next.js chunks and styles,
`/original/` artwork, terrain `.bin` files, frontend composition,
startup/trailer videos, and the full referenced audio set
(drones, drums, and sound/fight cue samples). 799 files, ~181 MB.
`MANIFEST.sha256` lists a SHA-256 for every mirrored file.

Known gaps:
- `/original/hfx-base.png` returns 404 on the origin (the app treats
  it as a locally generated marker atlas), so it is not included.
- World-selector globe textures are loaded by a name the static code
  does not spell out; numeric names (`globes/0.png` … `globes/30.png`)
  all 404 on the origin, so no globe file could be captured this way.

Serve the repository root with any static file server to run the page.
