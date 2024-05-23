# Generic
## Menu

[![](https://imgur.com/c1mSzY2.png)](https://i.imgur.com/c1mSzY2.png) 

### Carpet Accurate Placement Protocol
`Flexible Block Placement` and `Accurate Block Placement` will use the protocol implemented by Carpet mod.
> [!IMPORTANT]
> This is required for any block rotations to work, except for blocks whose orientation is determined by the block face it is placed on (hoppers, logs etc.)

<details>
<summary>Details</summary>

| Description  | Value |
| ------------- | ------------- |
| Data Type  | `boolean`  |
| Default Value  | `false`  |
| Possible Values  | `true` `false`  |

</details>

***
### Client Placement Rotation
Allows single player and client side placement rotations, such as `Accurate Placement` to work in single player without Carpet mod.

<details>
<summary>Details</summary>

| Description  | Value |
| ------------- | ------------- |
| Data Type  | `boolean`  |
| Default Value  | `false`  |
| Possible Values  | `true` `false`  |

</details>

***
### Fast Left Click Allow Tools
Allow `Fast Left Click` to work in survival while also holding tools

<details>
<summary>Details</summary>

| Description  | Value |
| ------------- | ------------- |
| Data Type  | `boolean`  |
| Default Value  | `false`  |
| Possible Values  | `true` `false`  |

</details>

***
### Fast Placement Remember Orientation
`Fast Block Placement` will remember the orientation of the first block you place. Otherwise block orientation will only be remembered with `Flexible Block Placement` enabled.

<details>
<summary>Details</summary>

| Description  | Value |
| ------------- | ------------- |
| Data Type  | `boolean`  |
| Default Value  | `false`  |
| Possible Values  | `true` `false`  |

</details>

***
### Free Camera Player Inputs
Attack (left click) and use (right click) actions while in `Free Camera` mode are executed through the actual player.

<details>
<summary>Details</summary>

| Description  | Value |
| ------------- | ------------- |
| Data Type  | `boolean`  |
| Default Value  | `false`  |
| Possible Values  | `true` `false`  |

</details>

***
### Free Camera Player Movement
Movement inputs while in `Free Camera` mode will move the player instead of the camera.

<details>
<summary>Details</summary>

| Description  | Value |
| ------------- | ------------- |
| Data Type  | `boolean`  |
| Default Value  | `false`  |
| Possible Values  | `true` `false`  |

</details>

***
### Hand Restock Pre
Items will be restocked to the hand before the hand is empty.

<details>
<summary>Details</summary>

| Description  | Value |
| ------------- | ------------- |
| Data Type  | `boolean`  |
| Default Value  | `false`  |
| Possible Values  | `true` `false`  |

</details>

***
### Hangable Entity Bypass Inverse
Inverts whether the player must be sneaking to target hangable entities (Item Frame or Painting)
| VALUE  | RESULT |
| ------------- | ------------- |
| TRUE  | Sneaking will bypass the entity.  |
| FALSE  | Sneaking will target the entity.  |
> [!IMPORTANT]
>Requires the `Hangable Entity Targeting Bypass` tweak to be enabled for this option to have any effect.
***
### Item Use Packet Check Bypass
Bypass the distance/coordinate check added in 1.18.2.
<details>

<summary>More Info</summary>

The check breaks the `Accurate Placement Protocol` and causes any blocks place with a property (e.g. rotation) to become ghost blocks.

There is no need to ever disable this option.

</details>

***
### Map Preview Require Shift
Whether holding shift is required for the `Map Preview` tweak.
***
### Permanent Sneak Allow In GUIs
Allows the `Permanent Sneak` tweak to work while GUIs are open.
***
### Placement Restriction Tied To Fast
Whether the `Placement Restriction Mode` will toggle on/off when you toggle `Fast Placement Mode` on/off.
***
### Potion Warning Beneficial Only
Whether only potions marked as "beneficial" will show warnings when about to run out.
***
### Remember Flexible From Click
Whether the `Flexible Block Placement` status will be remembered from the first placed block for the duration the use key (right click) is held down.
***
### Shulker Display Bg Color
Whether the `Shulker Box Preview` tooltip should match the colour of the shulker box.

`False`           |  `True` (Default Box) | `True` (Orange Box)
:-------------------------:|:-------------------------:|:-------------------------:
[![](https://imgur.com/pMtSYPC.png)](https://i.imgur.com/viyJqow.png)  |  [![](https://imgur.com/egV0US5.png)](https://i.imgur.com/egV0US5.png)  |  [![](https://imgur.com/viyJqow.png)](https://i.imgur.com/viyJqow.png)

***
### Shulker Display Require Shift
Whether holding shift is required for the `Shulker Box Preview` tooltip to display.
***
### Slot Sync Workaround
Prevents the server from overriding the durability or stack size of items being used quickly. (e.g. `Fast Right Click`, `Fast Block Placement` tweaks.)
***
### Slot Sync Workaround Always
Enables `slotSyncWorkaround` at all times, instead of only when using the `Fast Right Click` and `Fast Block Placement` tweaks. This is useful for functionality with other mods that may also quickly use items. (e.g Litematica's `Easy Place Mode`)
***
### Snap Aim Indicator
Whether to render the snap aim angle indicator.

<img src="https://imgur.com/F6xHOXO.png" alt="drawing" width="80%"/>

***
### Snap Aim Only Close To Angle
`Snap Aim` will only snap to the angle value set in `snapAimStep` when the player's aim is within a specified distance.\
This distance can be specified in `snapAimThresholdPitch` and `snapAimThresholdYaw`.
***
### Snap Aim Pitch Overshoot
Whether or not to allow overshooting the pitch angle from the normal +/- 90° up to +/- 180°.
***
### Zoom Adjust Mouse Sensitivity
Whether mouse sensitivity is reduced while `Zoom` is enabled and the `Zoom` hotkey is pressed.
***
### Block Type Break Restriction Warn
The type of warning message to show when using the `Block Type Break Restriction` tweak.
***
### Breaking Restriction Mode
The breaking restriction mode used when the `Breaking Restriction` tweak is enabled.
***
### Elytra Camera Indicator
When to render the pitch angle indicator when the `Elytra Camera` tweak is enabled.
***
### Entity Type Attack Restriction Warn
The type of warning message to show when using the `Entity Type Attack Restriction` tweak.
***
### Placement Restriction Mode
The placement restriction mode used when the `Placement Restriction` tweak is enabled.
***
### Hotbar Swap Overlay Alignment
The screen positioning of the `Hotbar Swap Overlay` tweak.
***
### Snap Aim Mode
Which snap aim mode to use.
***
### Chat Time Format
The timestamp format for chat messages when the `Chat Timestamp` tweak is enabled.
> Uses the [Java SimpleDateFormat](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html)
***
### Chat Background Color
The color of the background behind chat when the [`Chat Background Color`](#chat-background-color-1) tweak is enabled.

Default `#80000000`         |  Red `#60FF0000` | Yellow `#80FFFF00`
:-------------------------:|:-------------------------:|:-------------------------:
[![](https://imgur.com/2BEgGxG.png)](https://i.imgur.com/2BEgGxG.png)  |  [![](https://imgur.com/JXKkck3.png)](https://i.imgur.com/JXKkck3.png)  |  [![](https://imgur.com/bBkr22I.png)](https://i.imgur.com/bBkr22I.png)

***
### Flexible Block Placement Overlay Color
The block overlay color of the block the player is looking at when using the `Flexible Block Placement` tweak.

Default `#C03030F0`         |  Red `#60FF0000` 
:-------------------------:|:-------------------------:|
[![](https://imgur.com/ORPNncy.png)](https://i.imgur.com/ORPNncy.png)  |  [![](https://imgur.com/5UpvRzw.png)](https://i.imgur.com/5UpvRzw.png)  |
***
### Snap Aim Indicator Color
The color of the snap aim indicator background.

Default `#603030FF`         |  Red `#60FF0000` 
:-------------------------:|:-------------------------:|
[![](https://imgur.com/Nu8NMeU.png)](https://i.imgur.com/Nu8NMeU.png)  |  [![](https://imgur.com/3IDb81D.png)](https://i.imgur.com/3IDb81D.png)  |
***
### After Clicker Click Count
The number of right clicks to do per place block when the `After Clicker` tweak is enabled.
***
### Block Reach Distance
The block reach distance when using the `Block Reach Override` tweak.

`10`         |  `32`
:-------------------------:|:-------------------------:|
[![](https://imgur.com/VTl9wiO.gif)](https://i.imgur.com/VTl9wiO.gif)  |  [![](https://imgur.com/ER6S4BR.gif)](https://i.imgur.com/ER6S4BR.gif)  |

> 64 is the maximum value the sever allows.
***
### Angel Block Placement Distance
The distance from the player that blocks can be placed when using the `Angel Block` tweak.
> 5 is the maximum value the sever allows.
***
### Breaking Grid Size
The grid interval size when using the `Breaking Grid` tweak.
> [!TIP]
> Quickly adjust the value by scrolling with the mouse wheel while holding down the tweak's toggle keybind.
***
### Custom Inventory GUI Scale
The GUI scale value  used for inventory screens when `Custom Inventory Screen Scale` is enabled.
***
### Entity Reach Distance
The entity reach distance when using the `Entity Reach Override` tweak.
>`64` is the maximum value the sever allows.

>[!WARNING]
>Do no use a value `0.5 - 1` higher than the server game rules.
***
### Fast Block Placement Count
The max number of block to place per game tick when using the `Fast Block Placement` tweak.
***
### Fast Left Click Count
The number of left clicks per game tick when `Fast Left Click` tweak is used.
***
### Fast Right Click Count
The number of right clicks per game tick when `Fast Right Click` tweak is used.
***
### Fill Clone Limit
Adjusts the size limit of the `/fill` and `/clone` vanilla commands.
> [!NOTE]
> These values can also be changed with the vanilla gamerule `commandModificationBlockLimit`.
***
### Fly Deceleration Factor
How quickly the player will stop while flying when the `Custom Fly Deceleration` tweak is enabled.
***
### Fly Speed Preset 1 - 4
The fly speed for the `Fly Speed Presets 1-4` tweaks.
***
### Gamma Override Value
The gamma value used when the `Gamma Override` tweak is enabled.
***
### Hand Restock Pre Threshold
The stack size at which the `Hand Restock` tweak will restock if `Hand Restock Pre` is also enabled.
***
### Hotbar Slot Cycle Max
The last hotbar slot used for the `Hotbar Slot Cycle` tweak. The hotbar cycle will return to slot 1 after this max slot value.
***
### Hotbar Slot Randomizer Max
The last hotbar slot used for the `Hotbar Slot Randomizer` tweak. The random hotbar slot will be picked from slot 1 to this max slot value.
***
### Hotbar Swap Overlay Offset X
The horizontal offset for the `Hotbar Swap Base` overlay.
***
### Hotbar Swap Overlay Offset Y
The vertical offset for the `Hotbar Swap Base` overlay.
***
### Item Swap Durability Threshold
The durability in uses left for the `Swap Almost Broken Tools` tweak.
>[!NOTE]
> If this value is set above a tool's total durability, the tool will be swapped at 5% durability.
***
### Map Preview Size
The size of map previews in GUIs in pixels.

Preview Size `160`            |  Preview Size `256`
:-------------------------:|:-------------------------:
![](https://imgur.com/ZryrCje.png)  |  ![](https://imgur.com/bQFKJ0V.png)

***
### Periodic Attack Interval
***
### Periodic Use Interval
***
### Periodic Hold Attack Duration
***
### Periodic Hold Attack Interval
***
### Periodic Hold Use Duration
***
### Periodic Hold Use Interval
***
### Placement Grid Size
The grid interval size for the `Grid Placement Mode` tweak.
> [!TIP]
> Quickly adjust the value by scrolling with the mouse wheel while holding down the tweak's toggle keybind.
***
### Placement Limit
The maximum number of blocks the player is able to place per right click if the `Placement Limit` tweak is enabled.
> [!TIP]
> Quickly adjust the value by scrolling with the mouse wheel while holding down the tweak's toggle keybind.
***
### Potion Warning Threshold
The remaining duration (in ticks) of potion effects before the `Potion Warning` will show.\
> NOTE: There are 20 ticks in 1 second.
***
### Render Limit Item
Maximum number of dropped item entities rendered per frame.
Set to `-1` to disable.
***
### Render Limit XP Orb
Maximum number of XP orb entities rendered per frame.
Set to `-1` to disable.
***
### Sculk Sensor Pulse Length
The pulse length for Sculk Sensors when the `Sculk Pulse Length` tweak is enabled.
***
### Snap Aim Pitch Step
The pitch angle step of `Snap Aim`.
***
### Snap Aim Threshold Pitch
The pitch angle threshold in which the player's rotation will snap to using `Snap Aim`.
***
### Snap Aim Threshold Yaw
The yaw angle threshold in which the player's rotation will snap to using `Snap Aim`.
***
### Snap Aim Yaw Step
The yaw angle step of `Snap Aim`.
***
### Structure Block Max Size
The maximum dimensions for a structure block's saved area.
***
### Tool Switchable Slots
The hotbar slots that the `Tool Switch` tweak is allowed to switch tools to.
>[!NOTE]
>Tool Switch will still switch to tools outside of the specified slots if the correct tool is already on the hotbar.
***
### Tool Switch Ignored Slots
The hotbar slots that are ignored when using the `Tool Switch` tweak. Effectively disabling the tweak when using the specified hotbar slots.
***
### Zoom FOV
The FOV value used for the `Zoom` tweak.
***
***
***
# Fixes
### Elytra Fix
Elytra landing fix by Earthcomputer and Nessie
The elytra deployment fix is now in vanilla, so this will only affect landing.
***
### Mac Horizontal Scroll
Applies the same fix as the [HScroll](https://github.com/andyvanee/hscroll) mod while being compatible with MaLiLib based mods.
***
### Ravager Client Block Break Fix
Fixes Ravagers breaking blocks on the client side, preventing ghost blocks/block desyncs.
***
***
***
# Lists
### Break Restriction List Type
***
### Break Restriction Blacklist
***
### Break Restriction Whitelist
***
### Attack Restriction List Type
***
### Attack Restriction Blacklist
***
### Attack Restriction Whitelist
***
### Weapon Mapping
***
### Fast Placement Item List Type
***
### Right Click Block List Type
***
### Fast Right Click List Type
***
### Position Warning List Type
***
### Fast Placement Item Blacklist
***
### Fast Placement Item Whitelist
***
### Fast Right Click Block Blacklist
***
### Fast Right Click Block Whitelist
***
### Fast Right Click Blacklist
***
### Fast Right Click Whitelist
***
### Flat World Presets
***
### Hand Restock List Type
***
### Hand Restock Blacklist
***
### Hand Restock Whitelist
***
### Potion Warning Blacklist
***
### Potion Warning Whitelist
***
### Repair Mode Slots
***
### Unstacking Items
***
***
***
# Tweaks
### Accurate Block Placement
A simpler version of `Flexible Block Placement` (similar to the Carpet mod) basically either facing into or out from the block face clicked on.
***
### After Clicker
Automatically right clicks on the block just placed. Useful for repeaters, to quickly set the delay after placing.
> [!TIP]
> Quickly adjust the value by scrolling with the mouse wheel while holding down the tweak's toggle keybind.
***
### Aim Lock
Prevents the mouse from changing the player's facing direction by locks the yaw and pitch rotations to the current direction the player is looking.
***
### Angel Block
Allows the placement of blocks in mid-air. Only works in creative mode.
***
### Block Reach Override
Overrides the player's block placement reach distance with the one set in `Generic >> blockReachDistance`. 
> [!WARNING]
> This feature may not work at all on multiplayer servers or may have limited functionality.
***
### Block Type Break Restriction
Restricts which blocks you are able to break.\
\
**SEE:** [`blockBreakRestriction`](#fixes) config in the `Lists` menu to edit which blocks are restricted.
***
### Breaking Grid
Restricts breaking blocks to those in a grid pattern. Grid size is configurable.
\
**SEE:** [`breakingGridSize`](#fixes) config in the `Generic` menu to edit the grid size.
***
### Breaking Restriction
Only allows you to place blocks in a pattern specified by `Breaking Restriction Mode`.\
Possible patterns: Plane, Layer, Face, Column, Line, Diagonal
***
### Chat Background Color
Overrides the default chat background color.

> See: [`Generic >> Chat Background Color`](#chat-background-color) to change the background color.
***
### Chat Persistent Text
Stores any text in the chat input field on chat closure and restores it the next time the chat is opened.
***
### Chat Timestamp
Adds a timestamp prefix to chat messages.

> See: `Generic >> Chat Time Format` to change timestamp format.
***
### Command Block Extra Fields
Adds extra fields to the Command Block GUI for setting the Command Block name, and seeing stats results.
***
### Custom Fly Deceleration
Changes the fly deceleration in creative and spectator mode. This allows for less "glide" when releasing the movement keys.

> See: `Generic >> Fly Deceleration Factor` to edit deceleration value.
***
### Custom Inventory Screen Scale
Uses a custom GUI scale specifically for inventory screens. Other GUI elements such as the hotbar and menus will not be scaled.

> See: `Generic >> Inventory GUI Scale` to edit GUI scale value.
***
### Elytra Camera
Allows for the player's direction to be locked while holding `Elytra Camera Keybind`. This allows you to look around while flying straight.

>[!NOTE]
> Using this tweak in third person will make the player model look quite strange.

***
### Entity Reach Override
Overrides the entity reach distance. This will allow you to reach entities from up to 64 blocks away.

> See: `Generic >> Entity Reach Distance` to edit reach distance.

> [!WARNING]
> This feature may not work at all on multiplayer servers or may have limited functionality.
***
### Entity Type Attack Restriction
***
### Empty Shulker Boxes Stack
***
### Empty Shulker Boxes Stack On Ground
***
### Explosion Reduced Particles
***
### F3 Cursor
***
### Fake Sneaking
***
### Fake Sneak Placement
***
### Fast Block Placement
***
### Fast Left Click
***
### Fast Right Click
***
### Fill Clone Limit
***
### Fly Speed
***
### Flexible Block Placement
***
### Free Camera
***
### Gamma Override
***
### Hand Restock
***
### Hangable Entity Bypass
***
### Hold Attack
***
### Hold Use
***
### Hotbar Scroll
***
### Hotbar Slot Cycle
***
### Hotbar Slot Randomizer
***
### Hotbar Swap
***
### Inventory Preview
***
### Item Unstacking Protection
***
### Lava Visibility
***
### Map Preview
***
### Movement Keys Last
***
### Periodic Attack
***
### Periodic Use
***
### Periodic Hold Attack
***
### Periodic Hold Use
***
### Permanent Sneak
***
### Permanent Sprint
***
### Placement Grid
***
### Placement Limit
***
### Placement Restriction
***
### Placement Restriction First
***
### Placement Restriction Hand
***
### Player Inventory Peek
***
### Potion Warning
***
### Print Death Coordinates
***
### Pick Before Place
***
### Player List Always Visible
***
### Render Edge Chunks
***
### Render Invisible Entities
***
### Render Limit Entities
***
### Repair Mode
***
### Sculk Pulse Length
***
### Shulker Box Display
***
### Sign Copy
***
### Snap Aim
***
### Snap Aim Lock
***
### Sneak 1.15.2
***
### Spectator Teleport
***
### Structure Block Limit
***
### Swap Almost Broken Tools
***
### Tab Complete Coordinate
***
### Tool Switch
***
### Weapon Switch
Automatically switches to the best weapon for the targeted entity when attacking.
***
### Y Mirror
Enables the ability to use the `Placement Y Mirror` hotkey.
***
### Zoom
Enables the ability to use the `Zoom` hotkey.
***
***
***
# Hotkeys
### Accurate Block Placement Into
***
### Accurate Block Placement Reverse
***
### Breaking Restriction Mode Column
***
### Breaking Restriction Mode Column
***
### Breaking Restriction Mode Diagonal
***
### Breaking Restriction Mode Face
***
### Breaking Restriction Mode Layer
***
### Breaking Restriction Mode Line
***
### Breaking Restriction Mode Plane
***
### Copy Sign Text
***
### Elytra Camera
***
### Flexible Block Placement Adjacent
***
### Flexible Block Placement Offset
***
### Flexible Block Placement Rotation
***
### Fly Preset 1-4
***
### Free Camera Player Inputs
***
### Free Camera Player Movement
***
### Hotbar Scroll
***
### Hotbar Swap Base
***
### Hotbar Swap 1-3
***
### Inventory Preview
***
### Open Config GUI
***
### Placement Y Mirror
***
### Player Inventory Peek
***
### Placement Restriction Mode Column
***
### Placement Restriction Mode Diagnonal
***
### Placement Restriction Mode Face
***
### Placement Restriction Mode Layer
***
### Placement Restriction Mode Line
***
### Placement Restriction Mode Plane
***
### Sit Down Nearby Pets
***
### Skip All Rendering
***
### Skip World Rendering
***
### Stand Up Nearby Pets
***
### Swap Elytra Chestplate
***
### Carpet Accurate Placement Protocol
***
### Grab Cursor
***
### Tool Pick
***
### Write Maps As Images
***
### Zoom Activate
***
***
***
# Yeets
### Disable Armor Stand Rendering
Disables armor stand rendering.
***
### Disable Axe Stripping
Disables the ability to strip logs with you axe. Useful for

>[!NOTE]
> This will only prevent stripping bark from logs. Waxed copper is not affected by this tweak.
***
### Disable Bat Spawning
Disables bat spawning in singleplayer.

> [!WARNING]
> This feature may not work at all on multiplayer servers or may have limited functionality.
***
### Disable Beacon Beam Rendering
Disables the beacon beam from rendering.
***
### Disable Block Breaking Particles
Removes the particles when a block is broken.

>[!NOTE]
> This will not disable particles produced while breaking a block.

> Originally from [`UsefulMod`](https://github.com/Nessiesson/UsefulMod) by Nessie
***
### Disable Double Tap Sprint
Disables the ability to sprint by double tapping forward.
***
### Disable Boss Bar
Disables the boss bar from rendering.
***
### Disable Boss Fog
Removes the fog created from boss mobs

Fog On `FALSE`            |  Fog Off `TRUE`
:-------------------------:|:-------------------------:
![](https://imgur.com/4nWBxMV.png)  |  ![](https://imgur.com/Nxv1M11.png)

***
### Disable Chunk Rendering
Disables chunk re-rendering. This will make any block changes non-visible until this setting is disabled again, and the chunks are reloaded using `F3 + A` \
This can help increase fps in places with lots of block changes happening where the block changes do not need to be seen.
***
### Disable Client Entity Updates
***
### Disable Client Light Updates
***
### Disable Constant Chunk Saving
***
### Disable Creative Menu Infested Blocks
***
### Disable Dead Mob Rendering
***
### Disable Dead Mob Targeting
***
### Disable Entity Rendering
***
### Disable Entity Ticking
***
### Disable Falling Block Entity Rendering
***
### Disable First Person Effect Particles
***
### Disable Inventory Effect Rendering
***
### Disable Item Switch Render Cooldown
***
### Disable Mob Spawner Mob Rendering
***
### Nausea Effect
***
### Disable Nether Fog
***
### Disable Nether Portal Sound
***
### Disable Observer
***
### Disable Offhand Rendering
***
### Disable Particles
***
### Disable Portal GUI Closing
***
### Disable Rain Effects
***
### Disable Rendering Scaffolding
***
### Disable Render Distance Fog
***
### Disable Scoreboard Rendering
***
### Disable Shulker Box Tooltip
***
### Disable Shovel Pathing
***
### Disable Sign GUI
***
### Disable Sky Darkness
***
### Disable Slime Block Slowdown
***
### Disable Status Effect HUD
***
### Disable Tile Entity Rendering
***
### Disable Tile Entity Ticking
***
### Disable Villager Trade Locking
***
### Disable Wall Unsprint
***
### Disable World View Bob