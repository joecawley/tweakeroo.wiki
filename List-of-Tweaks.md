# Generic
### carpetAccuratePlacementProtocol
`Flexible Block Placement` and `Accurate Block Placement` will use the protocol implemented by Carpet mod.
> [!IMPORTANT]
> This is required for any block rotations to work, except for blocks whose orientation is determined by the block face it is placed on (hoppers, logs etc.)
***
### clientPlacementRotation
Enable single player and client side placement rotations, such as `Accurate Placement` to work in single player without Carpet mod.
***
### fastLeftClickAllowTools
Allow `Fast Left Click` to work in survival while also holding tools
***
### fastPlacementRememberOrientation
`Fast Block Placement` will remember the orientation of the first block you place. Otherwise block orientation will only be remembered with `Flexible Block Placement` enabled.
***
### freeCameraPlayerInputs
Attack (left click) and use (right click) actions while in `Free Camera` mode are executed through the actual player.
***
### freeCameraPlayerMovement
Movement inputs while in `Free Camera` mode will move the player instead of the camera.
***
### handRestockPre
Items will be restocked to the hand before the hand is empty.
***
### hangableEntityBypassInverse
Inverts whether the player must be sneaking to target hangable entities (Item Frame or Painting)
| VALUE  | RESULT |
| ------------- | ------------- |
| TRUE  | Sneaking will bypass the entity.  |
| FALSE  | Sneaking will target the entity.  |
> [!IMPORTANT]
>Requires the `Hangable Entity Targeting Bypass` tweak to be enabled for this option to have any effect.
***
### itemUsePacketCheckBypass
Bypass the distance/coordinate check added in 1.18.2.
<details>

<summary>More Info</summary>

The check breaks the `Accurate Placement Protocol` and causes any blocks place with a property (e.g. rotation) to become ghost blocks.

There is no need to ever disable this option.

</details>

***
### mapPreviewRequireShift
Whether holding shift is required for the `Map Preview` tweak.
***
### permanentSneakAllowInGUIs
Allows the `Permanent Sneak` tweak to work while GUIs are open.
***
### placementRestrictionTiedToFast
Whether the `Placement Restriction Mode` will toggle on/off when you toggle `Fast Placement Mode` on/off.
***
### potionWarningBeneficialOnly
Whether only potions marked as "beneficial" will show warnings.
***
### rememberFlexibleFromClick
Whether the `Flexible Block Placement` status will be remembered from the first placed block for the duration the use key (right click) is held down.
***
### shulkerDisplayBgColor
Whether the `Shulker Box Preview` tooltip should match the colour of the shulker box.
***
### shulkerDisplayRequireShift
Whether holding shift is required for the `Shulker Box Preview` tooltip.
***
***
***
# Fixes
### elytraFix
Elytra landing fix by Earthcomputer and Nessie
The elytra deployment fix is now in vanilla, so this will only affect landing.
***
### macHorizontalScroll
Applies the same fix as the [HScroll](https://github.com/andyvanee/hscroll) mod while being compatible with MaLiLib based mods.
***
### ravagerClientBlockBreakFix
Fixes Ravagers breaking blocks on the client side, preventing ghost blocks/block desyncs.
***
***
***
# Tweaks
***
***
***
# Hotkeys
***
***
***
# Yeets