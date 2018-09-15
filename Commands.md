This page is a detailed documentation of Blockbuster's **commands**. All **commands** in this document are presented in alphabetical order. *Sub-commands* are presented in logical order, though.

### Command Syntax Legend

|Symbol|Description|
|------|-----------|
|Wrappped in `<` and `>`|Required command argument.|
|Wrapped in `[` and `]`|Optional command argument.|
|`|` in the argument|Or (for example, `<a|b>` is a value either `a` or `b`).|
|`...` on the end of argument|Multiple values, semantics are usually described in appropriate section.|

# Action command

Action **command** is responsible for providing *sub-commands* for playing/recording **player recording**. It has *sub-commands* for recording a **player recording**, playing back **player recording**, stopping recording, and managing **client-side** player recordings.

For more information, see page about **[player recording](./Player-Recording)** and **[actors](./Actors)**.

## Recording player recordings

To record a player recording or stop recording, you would use following syntax of action **command**:

    /action record <filename> [x] [y] [z]

This will start recording **player recording** with name `<filename>`. You can also specify optionally `[x]`, `[y]` and `[z]` coordinates of **director block** to make it playback all **actors** except the one that has same `<filename>`. This is helpful if you want to be synchronize **player recording** with other **actors** from the same **director block** (`/action record` is also used by director block's `Record` button).

When you'll want to stop recording, you can either input the same command again, or use following *sub-command*:

    /action stop

## Playing back player recording

To playback already recorded **player recording**, you would use following syntax of action **command**:

    /action play <filename> [name_tag] [model] [skin] [invincibility]

This will play a **player recording** with a *ghost actor*. If only `<filename>` specified, it will playback **player recording** with dummy **actor**. Otherwise it will play an **actor** with given `[name_tag]` name, **custom model** `[model]`, `[skin]` and with `[invincibility]`. 

All of those arguments are strings, except `[invincibility]` flag. `[invincibility]` can be either `0`, `false` or `1`, `true`. By default it's `false`.

**Important**: you can't specify a Metamorph morph with this command. Unfortunately, this command only works with Blockbuster's **[custom models](./Custom-Models)**.

## Managing client loaded player recordings

Due to how **player recording** works, Blockbuster mod also provides some **commands** for managing **player recordings** in case if something unexpected may happen. Basically, to force unloading or reloading of **player recordings**.

You can request **player recording** from the server using this *sub-command* syntax:

    /action request <filename>

This will request a **player recording** from the server to be delivered on the client and saved in the memory for storage (until server will decide to unload **player recording**).

You can also clear loaded **player recordings** on the client. Simply invoke this *sub-command*:

    /action clear

# Director command

Director **command** starts, stops or toggles **director block** playback at specified coordinates. use following **command** syntax:

    /director <play|toggle|stop> <x> <y> <z>

The feedback message will be provided for every of these actions. If **command**, wouldn't be able to find a **director block**, it will inform you that there's no **director block** at given coordinates.

If you `play` while **director block** is already played, **command** will display error to you that it's already played. If you `stop` **director block** which isn't playing, **command** will display error to you that the **director block** isn't playing.

There is also following syntax of this *sub-command* which allows you to edit two flags of director block:

    /director <loop|disable_state> <x> <y> <z> <flag>

This syntax allows you to edit `Loops` and `Disable states` of director block. `<flag>` argument is a boolean value, and can be either `true`, `1` or `false`, `0`.

See a page about **[director block](./Director-Block)**, for more information.

# Model command

Model command is a **client-side** command which has some pretty useful utility functions related to models and textures.

## Reloading models

To reload models, you can use following *sub-command* syntax:

    /model reload [force]

This will reload models in Blockbuster mod. If `[force]` argument is omitted, then only the models whose files (`model.json`, `model.obj` or `model.mtl`) were modified will be reloaded. Otherwise, if `[force]` was specified as `1` or `true`, Blockbuster will reload all models, no matter whether the model was modified or not.

This command is useful for server owners, it allows you to reload server side models without reloading the server.

Also, keep in mind that Blockbuster by default is reloading models (with no force) once you enter one of the Blockbuster or Metamorph GUIs on the client side.

## Exporting models

To export a model from the game, you use following syntax of model **command**:

    /model export <mob_type> [data_tag]

You can cycle through available options for `<mob_type>` using "tab completion."

If the model was successfully exported, it will leave a message with the link to the exported **custom model** on your disk. Otherwise it may fail due to:

- Not a living mob type.
- IO error (not enough space, no permission to save file to the disk, etc.).

**Note**: this command isn't perfect and only suitable for exporting the general shape of the in-game model of simple mobs. You will likely want to edit the model in the integrated model editor to achieve the desired result for your model.

## Clearing the texture cache

With `/model clear` command, you can clear texture cache for any of Blockbuster skins. 

    /model clear [path]

This **command** will simple walk over all cached texture objects in Minecraft's texture manager and remove them (both from the manager and from GPU memory). This might be useful in the event if you stuck with *pink and purple* errored texture (after changing the path or renaming the file) or simply reloading only Blockbuster skins (instead of triggering the whole resource pack reloading mechanism).

Optional `[path]` argument allows you to narrow down the list of Blockbuster skins you want to clear.

## Replacing textures in texture cache

`/model` command also allows you to replace different cached textures in the texture manager.

    /model replace_texture <target> [replace]

Both `<target>` and `[replace]` arguments are resource location arguments in format `domain:path/to/some/resource` (for example `minecraft:textures/entity/pig/pig.png`).

If `[replace]` is specified, then this **command** would replace `<target>` with `[replace]`. Make sure that `[replace]` texture is already loaded in the texture manager. After you executed the command, you'll see the effect in changed texture.

Here's an example:

    /model replace_texture minecraft:textures/entity/pig/pig.png minecraft:textures/entity/enderman/enderman.png

This **command** example will replace pig's texture to enderman's texture. Make sure that both enderman's and pig's textures were **already loaded** (simply by placing both of them in the world).

To reverse the effect, i.e. change the texture back to what it was, simply don't specify `[replace]` argument.

    /model replace_texture minecraft:textures/entity/pig/pig.png
    
This command will change pig's texture back to pig.
    
**Note**: this **command** requires the knowledge of the Minecraft's engine.

# On head command

"On head" is a simple command which allows you to place currently item held in main slot into the head slot. The syntax of this command is pretty simple:

    /on_head

# Record command

In `1.4.7`, a new **command** was added to Blockbuster. This **command** is responsible providing *sub-commands* for working with **player recording** actions. It can be used for retreiving information about **player recording** or individual actions, searching for actions, and modifying them.

In `1.5`, Blockbuster introduces player recording editor GUI for editing actions. You can use it instead of `/record add`, `/record search` and `/record remove`, but there are also other useful *sub-commands* which aren't featured in the GUI, since those aren't as difficult to use.

For more information, see **[player recording](./Player-Recording)** and **[actions](./Actions)** pages.

## Get information about player recording

With `/record info` sub-command, you can get information about player recording. Use following syntax of the command:

    /record info <filename>

This command will output some properties of **player recording** such as version of format, delay betweeen frames, how many frames it contains, and few more.

## Duplicating player recording file

With `/record dupe` sub-command, you can create duplicate given player recording to a new file:

    /record dupe <filename> <new_filename>

This will create a copy of player recording `<filename>` file in the player recording folder under a `<new_filename>` file. This way you can back up easily player recording files, or use `/record clean` and `/record origin` to create some effects involving duplicate player recordings. 

## Get information about an action

With `/record get` sub-command, you can get the type and data of action. Use following syntax of the command:

    /record get <filename> <tick>

This command will output a list of actions, stating its type, index (at its `<tick>`) and data tag at tick `<tick>` in **player recording** named `<filename>`. 

This command will inform you if there's no action at `<tick>`, no available **player recording** named `<filename>` or the `<tick>` argument is out of bounds.

## Search for actions of specific type

With `/record search` sub-command, you can find actions for given type. Use following syntax of this sub-command:

    /record search <filename> <action_type> [limit] [output_tags]

This command will output ticks and indices, at which action with type `<action_type>` was found. You can also limit amount of entries to be output by specifying `[limit]` (-1 for unlimited) and whether you also want to see content of this action by specifying `[output_tags]` boolean (`1`, `true` or `0`, `false`) argument.

You can use *tab completion* for `<action_type>` argument.

## Modifying actions

First, let me explain indices. Every `<tick>` might store several actions, as it is explained in other documents related to **player recording**. To refer to given action in a `<tick>`, we use `[index]` argument. First action always starts at `0` index.

### Adding

And finally, with `/record` **command**, you're able to modify (add and remove) any action within **player recording**. Use following syntax of the **command**:

    /record add <filename> <tick> <action_type> [data_tag]

This **command** wil add an action at `<tick`> in **player recording** named `<filename>` with `<action_type>` with optional `[data_tag]` in the end of the list.

You can use *tab completion* for `<action_type>` argument. 

Some actions don't require usage of `[data_tag]`, while other do. `[data_tag]` argument is similar to structure of `/summon` command's `<data_tag>` [argument](http://minecraft.gamepedia.com/Commands#summon). For more information about constructing the `[data_tag]` argument, see **[actions](./Actions)** page.

### Removing

To remove an action, use `/record remove` *sub-command*:

    /record remove <filename> <tick> [index]

This **command** will remove an action in **player-recording** `<filename>` at given `<tick>` and `[index]`. If `[index]` argument is omitted, then this command will remove all actions at given `<tick>`.

## Modifying frames

### Changing origin

If you want to change the initial position (and maybe rotate the player recording from original origin), use following *sub-command* syntax:

    /record origin <filename> [rotation] [x] [y] [z]

This command will change the origin point of frames and actions to either `[x]`, `[y]` and `[z]` (if all three of them are specified), or to current player's position. Besides that, you can also specify `[rotation]` in degrees, which will rotate all frames and actions, across Y axis, relative to original origin point.

### Cleaning/replacing frame values

With `/record clean` command you can modify specific frame properties, and set it to a given value.

    /record <filename> <property> [value] [from] [to]

This command will take given player recording by `<filename>` and replace all values of given `<property>` from `[from]` to `[to]` to either given `[value]` (it accepts `~` relative values) or frame value found at `[from]` frame.

If `[from]` isn't specified, then this command will use `0` (first frame) as a default value.  
If `[to]` isn't specified, then this command will use length of the player recording.  
While `<property>` argument controls which property you want to modify. It can be one of those:

* `x` – position's x coordinate
* `y` – position's y coordinate
* `z` – position's z coordinate
* `yaw` – body's yaw angle
* `yaw_head` – head's yaw angle
* `pitch` – head's pitch angle

To make it appear less abstract, here are several examples.

#### Removing vertical head shaking

Let's say you recorded a dialogue scene, and you made a lot of vertical head shaking, and you need to remove that. Let's say you want to remove that only in a small section of the scene, somewhere around `100` and `400` ticks.

Use following command to remove vertical head shaking:

    /record clean dialogue_1 pitch ~ 100 400

`~` allows you to specify a relative value, in this case making the `[value]` argument omitting it. Which in result simply replaces all pitch values from `100` to `400` to original pitch value at frame `100`.

#### Creepy head turn

Let's say you're making a scene where the character's head suddenly turns another direction. Let's say this character's player recording filename is `monster`, this character must turn his head somewhere at around `200` ticks (i.e. ~10 seconds after beginning), and his head's rotation is 180˚.

To make the character suddenly turn his head, you need to use `/record clean` with following arguments:

    /record clean monster yaw_head 0 200

`yaw_head` specifies to change the yaw of the head, while `0` will change the actor's head yaw from 180˚ to 0˚ in all frames from `200` till the end of the of the player recording file.

In this situation you can also use `~180` or `~-180` instead of `0`.

## Prolonging a player recording

If you want to add a pause after and before playback of player recording, use following *sub-command* syntax:

    /record prolong <filename> <post_delay> [pre_delay]

`<post_delay>` adds a pause after player recording finished playing back on an actor, which makes it stay longer before disappearing, while `[pre_delay]` allows to specify a pause before playback starts.

## Teleporting to a given frame

To teleport to given frame in player recording, use following *sub-command* syntax:

    /record tp <filename> <tick>

This will teleport yourself to given tick in player recording by name `<filename>`. `<tick>` argument must be more or equal to `0` and less than player recording's length (use `/record info` to find it out).

## Side note regarding string arguments 

All string arguments (`<filename>`, `<model>`, `<skin>`, etc.) can't have spaces! 

That's due to the fact how Minecraft's command handler parses arguments, so make sure that you name your `<model>`, `<skin>` or `<filename>` arguments have no spaces.