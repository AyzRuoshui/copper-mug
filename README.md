# The Copper Mug

> *"Warm ale, cold bones, and a stool for every stranger."* — Bramble, keeper of the Mug

**The Copper Mug** is a persistent tavern that lives in a single Gno realm. Every wallet is a
patron, every patron gets a purse of copper, and the house game is a round of two-dice
**bones**. Work a shift, buy a round, roll the bones, climb the ledger — all of it on chain.

- **Live realm (Onyx testnet):** <https://onyx.testnets.gno.land/r/g1j2s4dxfg0emfn0jnduh2r7pafmzuqs02c4es2s/coppermug>
- **Realm path:** `gno.land/r/g1j2s4dxfg0emfn0jnduh2r7pafmzuqs02c4es2s/coppermug`
- **Chain:** Onyx (`onyx-1`), Gno v1.8.1
- **Demo video:** [`docs/demo.mp4`](docs/demo.mp4) (2:39, no audio — terminal + live gnoweb)
- **Language:** 100% Gno — no off-chain backend, no oracle, no admin keys.

![The Copper Mug home page on Onyx](docs/home.png)

## Demo

The video walks through one complete night at the Mug: `EnterTavern → WorkShift → BuyAle →
PlayBones → GiftAle → PlayBones`, then the resulting patron page, Hall of Fame, house rules and
tavern log. Everything shown is read back from Onyx; no mock data.

[![Watch the demo](docs/demo-poster.png)](docs/demo.mp4)

| Page | Screenshot |
| --- | --- |
| Patron ledger | ![Patron page](docs/patron.png) |
| Hall of Fame | ![Hall of Fame](docs/hall.png) |
| House rules | ![House rules](docs/rules.png) |
| Tavern log | ![Tavern log](docs/log.png) |

## Why it is fun

Most on-chain games stop at "connect wallet, click button". The Copper Mug is built around a
**night at the bar**:

- **A real loop, not a single action.** Work → drink → gamble → tip → climb. Every action
  feeds the next one, and the pub's ledger remembers it.
- **Ale changes the dice.** Each mug lets you reroll your lower die once on the next throw.
  Three mugs is the limit, so timing your drinking is part of the game.
- **The house is the opponent.** You play 2d6 against the house's 2d6, not against a pool of
  other players — the tavern is always open and always willing to take your copper.
- **A social ledger.** The Hall of Fame, the public tavern log, gifts between patrons and a
  per-patron rap sheet make the realm feel inhabited.
- **Nobody gets stuck.** A broke patron can always work a shift or take a charity cup, so a
  bad streak never bricks the game.
- **All play money.** Copper is minted by the realm. No GNOT is ever wagered, deposited or
  transferred by the game.

## How to play

Open the live realm, or call the realm directly with `gnokey`:

```bash
PKG="gno.land/r/g1j2s4dxfg0emfn0jnduh2r7pafmzuqs02c4es2s/coppermug"
RPC="https://rpc.onyx.testnets.gno.land:443"

# 1. Take a stool. A new patron receives 100 copper from the house.
gnokey maketx call -pkgpath "$PKG" -func EnterTavern -args "Bramble" \
  -gas-fee 100000ugnot -gas-wanted 10000000 -chainid onyx-1 -remote "$RPC" mykey

# 2. Work a shift: 15–25 copper, once every 10 blocks.
gnokey maketx call -pkgpath "$PKG" -func WorkShift ...

# 3. Buy an ale (12 copper, max 3). The next bones throw gets a friendly reroll.
gnokey maketx call -pkgpath "$PKG" -func BuyAle ...

# 4. Roll the bones. Wager 10–300 copper; higher 2d6 wins, ties push.
gnokey maketx call -pkgpath "$PKG" -func PlayBones -args 50 ...

# 5. Buy a round for someone else (15 copper).
gnokey maketx call -pkgpath "$PKG" -func GiftAle -args "Aster" ...

# 6. Broke? Take a charity cup (25 copper, 100-block cooldown).
gnokey maketx call -pkgpath "$PKG" -func ClaimCharity ...
```

No CLI? Every function is also exposed as a ready-made form on the **Actions** tab of the
realm page, so a judge can play from a normal wallet without touching a terminal.

## The rules

| Action | Cost / reward | Limits |
| --- | --- | --- |
| `EnterTavern(name)` | **+100 copper** welcome purse | one stool per wallet; name ≤ 20 chars, letters/digits/space/`'`/`-` |
| `WorkShift()` | **+15…25 copper** | once per 10 blocks |
| `BuyAle()` | **−12 copper**, +1 merriness | max 3 mugs; each mug rerolls your lower die once on the next throw |
| `GiftAle(name)` | **−15 copper**, +1 merriness to the target | target must exist and be under 3 mugs |
| `PlayBones(wager)` | 2d6 vs 2d6; win **+wager**, lose **−wager**, tie pushes | wager 10–300 copper, must be covered by purse |
| `ClaimCharity()` | **+25 copper** | only under 10 copper; 100-block cooldown |

**Progression.** The ledger tracks rounds, wins, losses, pushes, current and best streak, biggest
win, total won/lost, drinks and gifts. Titles go `Fresh Boot → Mug Regular (3 wins) → Bone Sharp
(10) → Tavern Legend (25)`. Badges: First Blood, Hot Hand (3-win streak), High Roller (200+
wager), Good Company (5 gifts), Regular (10 drinks).

**Pages.** `Render` serves `:rules` (house rules), `:hall` (Hall of Fame), `:log` (public tavern
log) and `:patron/<address>` (a patron's rap sheet), all linked from the home page.

## Under the hood

- One realm, no dependencies outside the Gno standard library.
- State lives in package-level maps/slices: `map[address]*Patron`, a name index, a bounded
  tavern log (last 40 entries), and house counters. All of it survives across transactions,
  blocks and node restarts because it is part of the realm's state.
- Caller identity comes from `cur.Previous().Address()`; the block height from
  `runtime.ChainHeight()`; every meaningful action emits a typed `chain.Emit` event
  (`PatronSeated`, `AleBought`, `ShiftWorked`, `BonesRolled`, …) so indexers and the UI can
  follow the tavern without reading storage.
- Dice are deterministic pseudo-randomness seeded by `address + block height + round number`
  and expanded with `adler32` + an xorshift step. No external randomness, no oracle, and the
  same seed can be replayed by anyone auditing a roll.
- `Render` is pure Markdown generated from state, with relative in-realm links
  (`/r/<pkgpath>:hall`) so navigation stays inside gnoweb.
- The realm is defensive: every mutating function validates membership, purse, caps and
  cooldowns with explicit `panic` messages that explain what to do next.

### Repository layout

```
copper-mug/
├── gnomod.toml       # realm module (gno 0.9)
├── tavern.gno        # state, economy, dice, progression
├── render.gno        # Markdown views: home, :rules, :hall, :log, :patron/<addr>
├── tavern_test.gno   # unit tests (economy, cooldowns, dice, names, pages)
└── docs/             # screenshots + demo video
```

## Develop and test

Requires the Gno toolchain (v1.8.1 used for deployment) and a checkout of the matching
`gnolang/gno` source tree.

```bash
# If you use the release binaries, point GNOROOT at a matching source checkout:
export GNOROOT=/path/to/gno
export PATH="$PATH:$HOME/.gno/bin"

gno test ./...      # unit tests
gno lint ./...      # vet-style checks
gnodev .            # local node + gnoweb at http://127.0.0.1:8888
```

> **Note:** the official `install.sh` may hit GitHub API rate limits. Downloading the
> `gno_linux_amd64.tar.gz` release and setting `GNOROOT` to a source checkout of the same
> version is a reliable fallback (the release binary otherwise looks for
> `/__w/gno/gno/gnovm/stdlibs`).

## Deploy

```bash
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<your-address>/coppermug" \
  -pkgdir . \
  -gas-fee 1000000ugnot -gas-wanted 60000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  <your-key>
```

The live deployment used ~40.1M gas and cost ~3.2 GNOT including storage. After the transaction
is included, allow a block or two for gnoweb's package cache before the realm renders.

- Deployment tx: `xsVsUrBBZLgQqGqaSOU6Hacl+PUZpZt2HnH1g6mXLts=` (height 1,669,025)
- First call tx: `iTJ1pF/RQz4rPGmiSwubdEp8jDoe/z3H7NlpnzNp3aw=` (height 1,669,048)

The full receipt, RPC verification commands and deployment notes are in
[`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).

## Roadmap

- **Tables:** let patrons open a private table and stake against each other, with the house
  taking a small rake.
- **More games:** knucklebones, a card table, and a dartboard that reuse the same copper purse.
- **Seasonal ledger:** weekly resets with permanent Hall-of-Fame plaques.
- **A proper front end:** a small React/TS client on top of the same realm, plus an indexer for
  the emitted events.
- **Community nights:** scheduled tournaments announced through the tavern log.

## License

MIT — see [LICENSE](LICENSE).

---

Built for the **DoraHacks Gnome Tavern** hackathon. The Copper Mug is an independent project and
is not affiliated with or endorsed by Gno.land or NewTendermint.
