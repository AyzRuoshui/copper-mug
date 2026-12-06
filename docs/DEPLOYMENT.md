# Deployment receipt

The Copper Mug is deployed on the **Onyx** testnet and can be verified independently through the
public RPC and gnoweb.

| Field | Value |
| --- | --- |
| Network | Onyx (`onyx-1`) |
| RPC | `https://rpc.onyx.testnets.gno.land:443` |
| gnoweb | <https://onyx.testnets.gno.land/r/g1j2s4dxfg0emfn0jnduh2r7pafmzuqs02c4es2s/coppermug> |
| Realm path | `gno.land/r/g1j2s4dxfg0emfn0jnduh2r7pafmzuqs02c4es2s/coppermug` |
| Deployer | `g1j2s4dxfg0emfn0jnduh2r7pafmzuqs02c4es2s` |
| Gno version | v1.8.1 |
| Deploy tx | `xsVsUrBBZLgQqGqaSOU6Hacl+PUZpZt2HnH1g6mXLts=` |
| Deploy height | 1,669,025 |
| Gas used | ~40.1M (60M requested after a 20M simulation failed) |
| Total deploy cost | ~3.2 GNOT (storage + gas) |
| First call tx | `iTJ1pF/RQz4rPGmiSwubdEp8jDoe/z3H7NlpnzNp3aw=` |
| First call height | 1,669,048 (`EnterTavern("Bramble")`) |

## Verify the realm

```bash
export PKG="gno.land/r/g1j2s4dxfg0emfn0jnduh2r7pafmzuqs02c4es2s/coppermug"
export RPC="https://rpc.onyx.testnets.gno.land:443"

# Render the home page straight from the chain
gnokey query vm/qrender -remote "$RPC" -data "$PKG:"

# Read a patron page (any address that has sat down)
gnokey query vm/qrender -remote "$RPC" -data "$PKG:patron/g15lhet8l3h29972ymga773q7tas6z5qpyweyq2t"

# Check the package source is stored on chain
gnokey query vm/qfile -remote "$RPC" -data "$PKG/tavern.gno"
```

Or open the gnoweb URL above and use the **Actions** tab to call any function with a Gno wallet.

## Notes

- The realm has no admin key, no upgrade hook and no withdrawal function. Copper is minted and
  burned entirely inside the realm; GNOT never enters the game.
- After `addpkg`, gnoweb can take a minute or two to refresh its package cache. `vm/qfile` is
  usually available before `vm/qrender`; this is normal.
- The deploy used the release binaries with `GNOROOT` pointed at a matching `gnolang/gno` v1.8.1
  checkout (the release binary otherwise looks for a CI-only stdlib path).
