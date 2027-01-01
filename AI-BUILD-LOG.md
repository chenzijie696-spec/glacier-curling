# AI build log (desensitized summary)

- Request: enter make.fun "Make the best curling game" free bounty; build first, show preview, submit after owner approval.
- Design: original 4-end curling vs CPU, 6 stones per team per end, mouse aim with trajectory preview, hold to charge, Q/E turn, Space sweep with brush trail, friction, elastic collisions/take-outs, hog-line rule, guards, standard scoring, hammer passes to non-scoring team, 3 difficulties, pause/restart.
- Implementation: single static Canvas 2D page in game/index.html, no libraries, no network requests; main.ts + vendored make.fun kit build dossier.json.
- Verification: local checks for scoring, blank end, collisions, stones settling, draw weight reaching house; dossier precheck passed with 3 real screenshots (aim/sweep/score, each under 256 KiB) captured from the running game in a desktop browser.
- No credentials, wallet keys, or personal data are included in this repository.
