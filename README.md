# SplitTab — split the tavern bill on-chain

Group bill-splitting escrow as a single Gno realm, built for the
**Gnome Tavern Hackathon** (DoraHacks / Gno.land) on the Onyx testnet.

An organizer opens a split for a fixed total divided into equal shares.
Each participant pays exactly one share into escrow. When every share is
in, the organizer withdraws the full total in one transaction. If the
deadline passes incomplete — or the organizer cancels — every payer
refunds their own share in full. Payouts only ever go to the organizer
(full total, only when complete) or back to each payer. The public
`Render` board shows every split, who paid, and how much is escrowed,
readable in a browser with no wallet.

## Flow

```
CreateSplit("Dinner", 3000000, 3, 24)   // 3 GNOT total, 3 shares, 24h
PayShare(1)  // -send 1000000ugnot, once per address
PayShare(1)  // second friend
PayShare(1)  // third friend -> status full
Withdraw(1)  // organizer receives 3 GNOT
// or, incomplete/cancelled:
CancelSplit(1); Refund(1)  // each payer reclaims 1 GNOT
```

## Rules (enforced on-chain)

| Rule | Detail |
|---|---|
| Shares | 2–50 equal shares; total must divide evenly; min share 1,000 ugnot |
| Pay | Exactly one share, direct user call only, one per address, before deadline |
| Withdraw | Organizer only, only when fully paid, exactly once |
| Cancel | Organizer only, only while incomplete |
| Refund | Payer only, after cancel or deadline-incomplete, exactly once |
| Coins | Non-payable functions reject attached coins, so nothing strands |

## Run tests

Requires the Gno toolchain v1.8.1 plus its source tree for stdlibs:

```
export GNOROOT=$HOME/.gno/src/gno-1.8.1
gno test -v .
gno lint .
```

24/24 tests pass: full cycle withdraw, validation, pay guards,
cancel+refund (incl. multi-payer), render, auth/state guards,
extra validation, coins rejected on non-payable functions,
expiry-refund, one-share-per-address, markdown escape, board cap,
exact boundary values, GNOT formatting, sequential ids, escrow
invariant across concurrent splits, overpay and wrong-denom
rejection, title trimming, unknown-split handling, paid-split
terminal state, cancelled-unrefunded escrow still held,
per-split render page contents.

## Deploy to Onyx testnet

Chain `onyx-1`, RPC `https://rpc.onyx.testnets.gno.land:443`,
faucet https://faucet.gno.land/ (Onyx, hCaptcha in browser).

```
gnokey add splittab-agent        # keep the mnemonic private
# fund the g1... address from the faucet, then set gnomod.toml module to
# gno.land/r/<your-g1-address>/splittab and:
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<your-g1-address>/splittab" \
  -pkgdir . -gas-fee 5000000ugnot -gas-wanted 50000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  -broadcast splittab-agent
```

Then browse `https://onyx.testnets.gno.land/r/<your-g1-address>/splittab`.

## Status

Deployed to Onyx testnet (`onyx-1`):
`gno.land/r/g1et3v3nfhxuac9pwa4tt3zl474ax9qepp4d4vmh/splittab`
(addpkg height 1816947, tx
`C+lBjXiC5m4NVFCPr5+0f1t7Ay5Ef+TbOVp1+NAqYHE=`).
Live page:
https://onyx.testnets.gno.land/r/g1et3v3nfhxuac9pwa4tt3zl474ax9qepp4d4vmh/splittab

Activation note (2026-12-13): the package is on-chain but Gno.land's
GPAS package-activation service for Onyx was degraded, so the realm
could not be rendered/called yet at last check. No redeploy is needed;
it activates once GPAS recovers, and an automated watcher then runs
the live CreateSplit -> PayShare x2 -> Withdraw demo. The bundled
`demo-video-v2.mp4` (61s, narrated) shows the playable frontend,
the flow and the real test run (13/13 at recording time; the suite is 24/24 now); a live on-chain demo
recording replaces it after activation.

## Playable frontend (hosted demo)

**Live demo: https://raw.githack.com/dululac-pixel/splittab-gnome-tavern/main/docs/index.html**
(static hosting of `docs/index.html` from this repo; the same folder is
GitHub-Pages-ready — Settings → Pages → deploy from `main` `/docs`.)

A dependency-free static web app (`frontend/index.html`, identical copy
in `docs/index.html`) that runs the full product flow in the
browser: open a split with named participants (add/remove before the
first payment), pay shares, withdraw when full, cancel/expire + refund,
escrow dashboard (held / paid out / refunded), searchable split board,
and a persistent activity history (localStorage). It mirrors the exact
realm rules and labels itself honestly: **local simulation** on this
page vs the **deployed on-chain realm** whose GPAS activation is still
pending — it makes no on-chain calls and claims no live chain state.
Open it in any browser, no wallet; `#demo` loads seed data.

## Security model & limitations

- Escrow invariant: payouts only go to the organizer (full total, only
  when every share is in) or back to each payer (cancel/expired).
  State is updated before sending, so double withdraw/refund reverts.
- `PayShare` requires a direct user call and exactly one share in
  `ugnot`; non-payable functions reject attached coins so funds
  cannot strand. One share per address.
- Trust assumption: the organizer can cancel any incomplete split
  (payers are refunded in full, but the split dies). Cancel is kept
  by design: it only ever returns funds early — removing it would
  trap payers until the deadline. Participants should only pay
  splits from organizers they trust to finish.
- Scope limits: equal shares only, no invite/allowlist (anyone can
  pay a share), no partial payments, titles are plain text sanitized
  for the Markdown board (all markdown metacharacters stripped).
  The board renders only the latest 20 splits (spam guard);
  per-split pages stay addressable by id. One share per address is
  the on-chain sybil bound; two addresses of one person still count
  as two participants.

MIT license.

## Repo vs on-chain source (2026-12-13)

The board cap (latest 20) and the wider markdown stripping landed in
this repo after the Onyx addpkg, so the repo is one hardening step
ahead of the deployed package. The escrow logic is unchanged. After
GPAS recovers and with organizer approval, the hardened source can be
deployed as a new package version; until then the deployed package
remains the height-1816947 source.
