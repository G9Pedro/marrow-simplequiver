# Simple Quiver (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Simple Quiver in the game](./docs/cover.webp)

![aim](./docs/aim.webp)
<!-- /pictures -->

An unofficial Marrow port of [Quiver](https://github.com/Strubbelkopp/Quiver) by Strubbelkopp for Minecraft `26.4.1`, written new in Blood after the behaviour of the upstream mod.

Not made by, endorsed by, or affiliated with Strubbelkopp or the upstream Quiver project.

## Install

In the Marrow launcher, or `marrow add simplequiver`.

## Status

Its in-game test, [`tests/e2e/simplequiver.json`](./tests/e2e/simplequiver.json), passes in the real Minecraft 26.4.1.

Tested with `SimHost` tests and a fuzz run against Marrow SDK `v0.3.18`. That a bow draws with its arrows only in the quiver, and everything drawn on screen, has been worked out from the host's code, not seen.

## What it does

Craft the quiver from three string and three leather or rabbit hide, in the shape of a bow. It can be dyed.

- Carry it anywhere in the inventory or in the off hand. It holds 256 arrows of mixed kinds.
- Arrows you pick up go into it.
- Bows and crossbows shoot the selected arrow from it.
- Hold **R** and turn the mouse wheel to select another kind. The selected arrow shows beside the hotbar.
- In an inventory screen, right-click to put arrows in or take a stack out, as with a bundle.
- Using it in the main hand drops everything in it.

The quiver is needed on the server and on every player's game.

## How the bow gets its arrow

The game only shoots arrows that are in a hand or the inventory. When you start to draw, one arrow is moved from the quiver into your off hand, or into an empty slot if the off hand is taken. A shot spends it. Otherwise it moves back when you let go. With Infinity and in creative it always moves back.

## Limits

- There is no worn quiver: no Trinkets slot, no chest slot and no model on the player's back.
- If the off hand is taken and no empty slot comes before the first arrow stack in your inventory, the bow does not use the quiver. With arrows in the inventory it shoots those.
- With a shield in the off hand, the quiver's arrow goes to an inventory slot and your screen may show the shield raised during the first draw instead of the bow.
- A quiver inside a shulker box or bundle keeps its arrows but does not feed a bow or take pickups.
- In the creative inventory screen, right-clicking does not work the quiver.
- If you quit, the server stops or you move the arrow yourself during a draw, the arrow stays in your inventory.
- If more arrows of the same kind reach your inventory during a draw and join the one being drawn, the wheel does not change the selection until you let go.
- Removing this mod removes its items, arrows included.

See [PARITY.md](PARITY.md) for every feature and difference.

## Licence

The new code is MIT (`LICENSE`). The upstream mod is MIT, copy in `LICENSE-UPSTREAM`.
