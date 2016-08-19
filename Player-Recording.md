The player's actions can be recorded via the `/action record` command or by 
interacting (right clicking the) with actors.

The following actions are supported by this mod:

* Basic walking, jumping, looking, sprinting, swinging with left hand, and
  sneaking
* Interacting with blocks (opening doors/gates, pushing buttons, toggling
  levers). Blocks like furnaces, chests and crafting table **aren't supported**!
* Placing and breaking blocks
* Holding items in both arms
* Equipping armor
* Send (formatted messages) in chat (use `[` instead of `§` for formatting)
* Mounting entities
* Shooting arrows
* Flying the elytra

Recorded actions are stored in the `blockbuster/records` folder in world's save
folder.

Recorded player actions can be played either by `action play` command or by using 
*playback button* when an actor entity is tied to director block.

See Commands section for more reference about the commands.

**Side note**: this mod records only player's actions, not his visual look, so
recording yourself with morphing mods, or mods that modify your player model
won't affect the playbacked actors (actors will not look like a chicken or will
not have hat or cape). Only armor would be visible.