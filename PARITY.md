# Parity with Quiver

Upstream: `Strubbelkopp/Quiver`, commit `236ed21d17694fb3ac04ae93ddc0504a6304413a`.

| Upstream | Here |
|---|---|
| Item stacks to one, same recipe, `c:leather` and `c:arrows` tags, combat tab after the crossbow | Same |
| Dyeable, default colour `#cc7b46` | Same. Washing in a cauldron was not possible upstream either. |
| Worn in a Trinkets quiver slot, or in the chest slot without Trinkets | Not ported. It works from the inventory or the off hand. |
| Model of the quiver on the wearer's back | Not ported, as there is no worn quiver |
| 256 arrows of mixed kinds; a new kind goes first and the selection stays | Same |
| Arrows on the ground and stuck arrows go into the quiver | Same, into the first carried quiver with room |
| Bow and crossbow take the selected arrow; an arrow in a hand comes first | Same, by moving one arrow into the inventory for the draw (see README). Custom `c:arrows` items the game does not accept as arrows are stored but not shot. |
| Quiver arrow comes before inventory arrows | Same, except when no slot would be picked first (see README) |
| R held with the wheel cycles, with a message above the hotbar | Same |
| Selected arrow in a slot beside the hotbar | Same; hidden while a screen is open |
| Right-click inserts and removes in inventory screens | Same, except in the creative inventory screen |
| Removing part of a stack over 64 moves the selection to another kind | The selection stays |
| Use drops everything | Same, main hand only: a failed bow draw falls through to the off hand and would empty the quiver |
| A destroyed quiver spills its arrows | Same |
| Item model shows how full it is | Same |
| Bar under the icon | Same colour; shown while it holds anything |
| Tooltip with a bundle-like grid, selected arrow and fill | Same parts; slot graphics of the current game, at most 63 kinds drawn |
| Pickup counts towards statistics and advancements | As the host does it for absorbed pickups |
