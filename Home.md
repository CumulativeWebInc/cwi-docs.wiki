# Cumulative Web Inc — Program State

Living program status. **Last verified 2026-09-30 ~09:00 EDT.** Facts here are scan-verified or labeled pending.

## Live products

| Product | Try it | Status |
|---|---|
| Cumulative Radio 365 — 24/7 indie radio station | https://cumulative-radio-365.pages.dev | **Live 2026-09-30** — secure stream verified (MP3 over TLS), green ON AIR badge |
| Radio 365 advertising program | https://cumulative-radio-365.pages.dev/advertise | **Live 2026-09-30** — advertiser inquiry form (Turnstile-protected), human vetting queue, JSON/CSV export |
| ERC-8004 Trust Verdict Checker | https://cumulativewebinc.github.io/cwi-trust-verdict-checker/ | **Launched 2026-09-28** |
| x402 Paid API (Base mainnet, USDC) | https://cwi-x402-api-production.up.railway.app/pricing | **Launched 2026-09-28** — 10 paid routes, 7 free-forever |
| Agent Personality Kit | https://cumulativewebinc.github.io/agent-personality-kit/ | Live |
| KingCode Lens demo (Meta Ray-Ban Display web apps) | https://cumulativewebinc.github.io/cwi-kingcode-lens/ | Live demo v1.0.0 |
| Gear Ledger 3D (concept mockup, sample data) | https://cumulativewebinc.github.io/gear-ledger-3d-mockup/ | Live concept |
| CWI Learn (AI learning surface) | https://cumulativewebinc.github.io/cwi-learn/ | Live since 2026-09-15 |

## Radio 365 — station & advertising (2026-09-30)

- **Station live:** portal at https://cumulative-radio-365.pages.dev; secure stream https://stream.cumulativeweb.com:8443/radio (verified HTTP 200, MP3 bytes, live metadata rotation); ON AIR badge green, listener-verified.
- **Advertising program live:** `/advertise` page with inquiry form posting to the `cumulative-radio-365-api` Worker (`ADMIN_KEY` + `TURNSTILE_SECRET` secrets, `RADIO_MEDIA` R2 binding); inquiries land in a `pending` vetting queue — nothing runs and no fee is collected until human approval; JSON and CSV export of inquiries.
- **Ad spots:** English 53s spot approved; Brazilian Portuguese 59s spot built 2026-09-30 (Portuguese voice, Portuguese on-screen text, timing re-derived from the Portuguese narration).
- **Social push:** Portuguese video publishing to @cumulativeweb (Instagram / Threads / X) in flight.

## Arcade games

| Game | Play | Status (2026-09-28) |
|---|---|
| Street Kings — original IP-clean beat-'em-up | https://cumulativewebinc.github.io/arcade/street-kings/ | Repair in flight |
| Barrel King | https://cumulativewebinc.github.io/arcade/barrel-king/ | Freeze-at-top fix shipped — re-test pending |
| Crown Climb | https://cumulativewebinc.github.io/arcade/crown-climb/ | Passed device playtest |
| Word Signal | https://cumulativewebinc.github.io/arcade/word-signal/ | Highlight-bar repair in flight |
| Cover Pieces | https://cumulativewebinc.github.io/cwi-cover-pieces/ | Live |
| TAG CITY — full-screen portrait action game | — | In development |

## In the queue

- **Byline** — invite-only press interview service at https://cumulativeweb.com/press. Tagline: *"Your story, in your words, on the record."* Launch announcement pending final approval.

## Music program — That Boy Hi Hat

- 24-track catalog; AI Learning Set playlist live; 25-episode catalog podcast in Spotify's directory since 2026-09-25.
- Verified playlist placements holding across 3 playlists (incl. Eric Alper's "360°: The Best Indie Music" and Audiartist "New Rap Hits").
- Press: Hype Off Life acknowledged the 9/14 submission — reply received, no coverage yet.

## Releases — 2026-09-30

- **Dre50 — "vai vem vem"** (single): released 2026-09-30, delivered to stores. UPC `700573334051`, ISRC `QTAZU2645608`. Written and produced by Dre50, co-produced by Black Lansky. Label: Cumulative Web Inc. Streaming: [Spotify](https://open.spotify.com/album/3VjeH7Xagddg894HgFNHts?si=zraKQH4gRhmEbVypEJee-Q) · [Apple Music](https://music.apple.com/us/album/vai-vem-vem-single/6817566689) · [Amazon Music](https://music.amazon.com/tracks/B0HLJHV8HB?marketplaceId=ATVPDKIKX0DER&musicTerritory=US&ref=dm_sh_RVxz4ZDDrCNfs66a4a50GUvVv) · [Tidal](https://tidal.com/album/565618414/u)

## Trust & verification

- ERC-8004 trust layer · deterministic Verdict Engine ("insufficient data" over invented scores) · hash-chained Gear Ledger · off-chain EAS attestations anchoring agent memory.

*Maintained by Cumulative Web Inc.*