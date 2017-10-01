This page is a detailed documentation of these **commands**. All **commands** in this document are presented in alphabetical order. *Sub-commands* are presented in logical order, though.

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

This will start recording **player recording** with name `<filename>`. You can also specify optionally `[x]`, `[y]` and `[z]` coordinates of **director block** to make it playback all **actors** except the one that has same `<filename>`. This is helpful if you want to be synchronize **player recording** with other **actors** from the same **director block**.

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

If you `play` while **director block** is already played, **command** will inform you that it's already played. If you `stop` **director block** which isn't playing, **command** will inform you that the **director block** isn't playing.

# Model command

Model command is a **client-side** command which has some pretty useful utility functions related to models and textures.

## Requesting models

To request models from the server, you simply type in the **command** line:

    /model request

There are no arguments for this **command**. When the models from the server has arrived on the client, this **command** will inform how much models and skins have been downloaded from the server.

## Exporting models

To export a model from the game, you use following syntax of model **command**:

    /model export <mob_type> [data_tag]

You can cycle through available options for `<mob_type>` using "tab completion."

If the model was successfully exported, it will leave a message with the link to the exported **custom model** on your disk. Otherwise it may fail due to:

- Not a living mob type.
- IO error (not enough space, no permission to save file to the disk, etc.).

**Note**: this command isn't perfect and only suitable for exporting the general shape of the in-game model of simple mobs. You will likely want to edit the model in [McME](https://mchorse.github.io/mcme/) or integrated model editor to achieve the desired result for your model.

## Clearing the texture cache

With `/model clear` command, you can clear texture cache for any of Blockbuster skins. 

    /model clear

This **command** will simple walk over all cached texture objects in Minecraft's texture manager and remove them (both from the manager and from GPU memory). This might be useful in the event if you stuck with *pink and purple* errored texture (after changing the path or renaming the file) or simply reloading only Blockbuster skins (instead of triggering the whole resource pack reloading mechanism).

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

# Record command

In `1.4.7`, a new **command** was added to Blockbuster. This **command** is responsible providing sub-commands for working with **player recording** actions. It can be used for retreiving information about **player recording** or individual actions, searching for actions, and modifying them.

For more information, see **[player recording](./Player-Recording)** and **[actions](./Actions)** pages.

## Get information about player recording

With `/record info` sub-command, you can get information about player recording. Use following syntax of the command:

    /record info <filename>

This command will output some properties of **player recording** such as version of format, delay betweeen frames, how many frames it contains, and few more.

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

## Side note regarding string arguments 

All string arguments (`<filename>`, `<model>`, `<skin>`, etc.) can't have spaces! 

That's due to the fact how Minecraft's command handler parses arguments, so make sure that you name your `<model>`, `<skin>` or `<filename>` arguments have no spaces.