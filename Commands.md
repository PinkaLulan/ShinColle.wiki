## `/shipinfo`
* Authority: All Player
* Purpose: show ship info


## `/shipchangeowner <Player Name>`
* Authority: OP only
* Purpose: change ship's owner

OP, Ship and Player A must be online and in the same dimension (world).<br>
The OP's mouseover ship's owner will be changed to the Player A.

## `/shipupdateowneruid [Player Name]`
* Authority: All Player
* Purpose: update ship's owner UID

If the ship does not respond, try this command to fix the bug. OP can specify a player to update the UID.

> This command only affects the ship in the loaded chunk and the player must be online.<br>
> If the command does not work, try /shipchangeowner to change ship's owner 1 by 1.

## `/shipattrs <Ship LV> [<HP LV> <ATK LV> <DEF LV> <A.SPD LV> <M.SPD LV> <Range LV>]`
* Authority: OP only
* Purpose: change ship attributes

Change mouseover ship's level and six main attributes level. Valid value: Ship LV = 1~150, Attrs LV = 0~100.

## `/shipcleardrop [range]`
* Authority: OP only
* Purpose: remove drop item (grudge entity)

Remove drop item entity within range, default range = 128 blocks.

## `/shipemotes [emo]`
* Authority: All Player
* Purpose: Show emotes
> Alias:/em, /emo, /emote, /emotes

Use "tab" key to show emotes list when typing.

## `/shipstopai`
* Authority: OP only
* Purpose: stop ship AI

Stop all ship, hostile ship, ship mounts AI and update methods for emergency like entity dupe bug. 

## `/shipkill <Ship ID> [range]`
* Authority: OP only
* Purpose: remove ship

Remove specific class ship within range (default range = 128 blocks) for emergency like entity dupe bug.

The ship ID is same with the metavalue of ship spawn egg.

## `/ship <list> | <get> <Ship ID> | <del> <Ship ID>`
* Authority: OP only: get, del
* Purpose: list or respawn ship

> list : list all ship cache data, D/E means Dead/Exist in the world.<br>
> get : summon or respawn ship, the user have to get close to ship within 64 blocks.<br>
> del : delete the specific ship cache.

OP can use this command to summon/respawn missing ship. Non-OP user can search ship cache only.