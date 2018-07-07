This page describes **player recording** actions. It's quite useful for those who are wondering about the format of actions, or who want to construct actions with `/record add` command.

It's possible to construct all of those actions in the player recording editor GUI (without knowing the format) as well.

Also, for more information, see **[commands](./Commands)** and **[player recording](./Player-Recording)** pages.

## What is an action?

An action is a special member in **player recording**'s frame, which is responsible for executing some custom actions either with actor or in the world.

Actions stored in frame's compound tag in a list of compound tags (so you can have multiple actions executed per frame). Actions will store its type along with some specific data per type.

## Actions

This section describes every action available in Blockbuster. Some actions have been available in the past but were removed and aren't listed here. Only present actions are listed here.

Title of every action also includes *string* name and *byte* ID value of the action (in parentheses).

### Chat action (`chat`, 1)

This action is responsible for sending a chat message to all online players on the server. It has only one attribute besides its type:

* `Message` (string) – message to be sent to all online players. Supports formatting, every `[` character will be replaced with `§`. For more information about formatting, see [formatting codes](http://minecraft.gamepedia.com/Formatting_codes) page on Minecraft wiki.

Example of usage with `/record add`:

    /record add notch 10 chat {Message:"Look, [6gold[r!"}

### Swipe action (`swipe`, 2)

This action makes actor swipe his hand. It has no additional data.

Example of usage with `/record add`:

    /record add notch 10 swipe

### Drop action (`drop`, 3)

This action makes actor drop an item. Besides its type, it also stores compound tag that describes an item which supposed to be dropped:

* `Data` (compound tag) – data that describe an item. See [item data tag specification](http://minecraft.gamepedia.com/Player.dat_format#Item_structure) for more information about how to set it up. 

Example of usage with `/record add`:

    /record add notch 10 drop {Data:{id:"minecraft:sand",Count:1}}

### Equip action (`equip`, 4)

This action makes an actor equip one of 6 slots with an item (two hands, head, chest, leggings and feet). Besides its type, it also stores slot ID, item's ID and data tag which describes an item:

* `Slot` (byte) – slot to which item will be equipped. It should be between 0 and 5.
    * `0` – main hand (right hand)
    * `1` – feet
    * `2` – legs
    * `3` – chest
    * `4` – head
    * `5` – off hand (left hand)
* `Id` (short) – numerical ID of the item. It was inherited from Mocap (forgot to review the code), basically it's used to identify whether to equip or *unequip* item provided in this action. Use `-1` to *unequip* item. For equipping, use anything above and equals to `0`.
* `Data` (compound) – data that describe an item. See [item data tag specification](http://minecraft.gamepedia.com/Player.dat_format#Item_structure) for more information about how to set it up. 

Example of usage with `/record add`:

    /record add notch 10 equip {Slot:0,Id:0,Data:{id:"minecraft:diamond_sword",Count:1}}

### Shoot arrow action (`shoot_arrow`, 5)

This action makes an actor shoot an arrow. Besides its type, it also stores the charge of the arrow:

* `Charge` (byte) – arrows charge. `20` is the most powerful.

This action can shoot only regular arrows.

Example of usage with `/record add`:

    /record add notch 10 shoot_arrow {Charge:20}

### Place block action (`place_block`, 7)

This action is responsible for placing a block in the world. This action is also responsible for placing multi-blocks (very stupid solution, I agree). Besides its type, it also stores information about the block and where to put it:

* `X` (int) – x coordinate of postion
* `Y` (int) – y coordinate of postion
* `Z` (int) – z coordinate of postion
* `Meta` (byte) – variant of the block (between 0 and 15)
* `Block` (string) – ID of the block, like `minecraft:stone` or `minecraft:sand`

Example of usage with `/record add`:

    /record add notch 10 place_block {X:0,Y:3,Z:0,Meta:0,Block:"minecraft:tnt"}

### Mounting action (`mounting`, 8)

This action is responsible for mounting or dismounting an actor with other entity. Besides its type, it also stores UUID of the entity and a flag which indicates whether it's a mount or dismount action:

* `Most` (long) – most significant bit of UUID
* `Least` (long) – least significant bit of UUID
* `Mounting` (long) – most significant bit of UUID

`Most` and `Least` aren't necessary. If other entity by given UUID cannot be found, then actor tries to mount an entity which is within its reach (5 blocks away max).

Example of usage with `/record add`:

    /record add notch 10 mounting {Most:0,Least:0,Mounting:1b}

### Interact with block action (`interact_block`, 9)

This action interacts with a block. It's responsible for such things as pressing a button, toggling a lever or opening a door. Besides its type, this action also stores a position of a block to interact with:

* `X` (int) – x coordinate of postion
* `Y` (int) – y coordinate of postion
* `Z` (int) – z coordinate of postion

This action doesn't work with inventory blocks, and may **crash** the game when interacting with chests, for example.

Example of usage with `/record add`:

    /record add notch 10 interact_block {X:10,Y:4,Z:10}

### Break block action (`break_block`, 10)

This action breaks a block in the world. See `interact_block` action for data definition, because `break_block` action derives from `interact_block` action.

Example of usage with `/record add`:

    /record add notch 10 break_block {X:10,Y:4,Z:10}

### Morph action (`morph`, 12)

This action morphs (or demorphs) an actor. Morphs are provided by Metamorph. Beside its type, there are two syntaxes of this action:

* Blockbuster's **custom model** legacy syntax:
    * `Model` (string) – name of the **custom model**
    * `Skin` (string) – name of the skin
* Metamorph's syntax:
    * `Morph` (compound):
        * `Name` (string) – name of the morph
        * variable keys ...

For Metamorph's syntax, there might be different types of morphs, and there they will have different set of data.

Example of usage with `/record add`:

    /record add notch 10 morph {Model:"steve",Skin:"notch_laughs_1"}
    
    # Same thing but with Metamorph's syntax
    /record add notch 10 morph {Morph:{Name:"blockbuster.steve",Skin:"blockbuster.actors:steve/notch_laughs_1"}}

### Attack action (`attack`, 13)

This action is responsible for attacking other entities. Other entities will always receive `2.0` (but it may change in the future). This action stores no additional data.

Example of usage with `/record add`:

    /record add notch 10 attack

### Damage action (`damage`, 14)

This action damage the actor. This is currently used to record a player which executes `/kill` command. Yeah... Besides its type, this action also stores how much damage to inflict:

* `Damage` (float) – how much damage to apply. `20.0` is 10 hearts, this will kill the actor.

Example of usage with `/record add`:

    /record add notch 10 damage {Damage:5}

### Morph action action (`morph_action`, 15)

This action is responsible for executing morph action. If actor's morph doesn't have an action, it does nothing. This action doesn't store additional data.

Example of usage with `/record add`:

    /record add notch 10 morph_action

### Command action (`command`, 16)

This action is responsible for executing a command based on actor. `~` values would be relative to actor's position. Beside its type, it will also store the command to be executed:

* `Command` (string) – command to be executed on playback

Example of usage with `/record add`:

    /record add notch 10 command {Command:"/kill @e"}

### Break block animation action (`break_animation`, 17)

This action is responsible for triggering the breaking block animation (cracks on the block sides). Beside its type, it also stores the progress of the crack:

* `X` (int) – x coordinate of postion
* `Y` (int) – y coordinate of postion
* `Z` (int) – z coordinate of postion
* `Progress` (int) – the progress of the crack (values `0-9` are cracks, and anything else removes cracks)

Example of usage with `/record add`:

    /record add notch 10 break_animation {X:0,Y:4,Z:0,Progress:5}

### Use item action (`use_item`, 18)

This action is responsible for triggering use item method of one of the currently held items. Beside the type, it also stores the hand on which use item action should be executed:

* `Hand` (byte) – the hand (`0` is the main hand and anything else is off hand)

**Note**: the actors should actually hold some item in the hand in order for this action to take any effect.

Example of usage with `/record add`:

    /record add notch 10 use_item {Hand:0b}
    
### Use item block action (`use_item_block`, 19)

This action is responsible for triggering use item block method of one of the currently held items. Beside the type, it also stores the hand on which use item action should be executed, and other data related to item block use method:

* `Hand` (byte) – the hand (`0` is the main hand and anything else is off hand)
* `PosX` (int) – x coordinate of block to use on the item
* `PosY` (int) – y coordinate of block to use on the item
* `PosZ` (int) – z coordinate of block to use on the item
* `Facing` (byte) – which block face did player used when executing this action:
    * `0` – down
    * `1` – up
    * `2` – north
    * `3` – south
    * `4` – west
    * `5` – east
* `HitX` (float) – x coordinate of hit vector within the block (the value should be between 0-1)
* `HitY` (float) – y coordinate of hit vector within the block (the value should be between 0-1)
* `HitZ` (float) – z coordinate of hit vector within the block (the value should be between 0-1)

**Note**: the actors should actually hold some item in the hand in order for this action to take any effect.

Example of usage with `/record add`:

    /record add notch 10 use_item_block {Hand:0b,PosX:0,PosY:4,PosZ:10,Facing:1,HitX:0.25,HitY:1,HitZ:0.75}