# Groyper Observatory

## О проекте / токене

Oldest living memecoin on Ton 💎 The very first Groyper in crypto 🐸 Saving the world from the cult ✊

Самоописание из метаданных токена; заявления проекта не проверены независимо.

Источники (проверены 2026-11-25):

- <https://tonapi.io/v2/jettons/EQAtwo6qMNwtr0iTA9eKVZ32cuACFJ0VKd78GrBWOe83-X1P>

Generated from https://github.com/Freebielife/TON-Observatory-Template.

Run python3 -m scripts.refresh_observatory; python3 build.py; python3 verify.py.
Publish index.html in TON Sites only after independent on-chain verification.
The snapshot contains only data returned by the collectors. Missing sections remain explicitly marked.
Only native TON swap pairs supported. Locks, staking and custom project NFT badges are configured through project.json and verified against TonAPI.
GitHub Actions update workflow: `.github/workflows/update.yml`; the shared external scheduler registration is managed separately.

Foundation version: 1.3.0. Holders show 10, expandable to top 20.
`project.json` is the per-project specification. Contract/pool/precision changes require regenerating from the factory; do not reuse another token's snapshot.
Run `python3 build.py` for an atomic bundle and `build/report.json` size report.
No external fonts, scripts or images are needed to render the saved page. Fresh data checks and manual wallet lookups require network access.
Cloudflare dispatch registration and GitHub repository access remain separate deployment steps. No credentials go into HTML.

## GROYP configuration

Contract: `0:2dc28eaa30dc2daf489303d78a559df672e002149d1529defc1ab05639ef37f9`; decimals: 9.

Hero: user-supplied image(20261125-180730).png. Section flag: explicitly selected TONecoFlags #193.

Project links from the exact contract metadata (checked 2026-11-25):

- https://groyponton.xyz (HTTP 200 during setup)
- https://x.com/groyp_on_ton
- https://t.me/GroyperonTon
- https://t.me/groyp
- https://t.me/anygroyp

Telegram and X returned HTTP 403 in the setup environment, so page contents could not be independently inspected. Claims of being the oldest/first are attributed self-description, not independently established history.
