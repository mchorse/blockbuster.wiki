This mod provides lots of **commands**. This page is a detailed documentation of these **commands**. All **commands** in this document are presented in alphabetical order. *Sub-commands* are presented in logical order.

### Command Syntax Legend

|Symbol|Description|
|------|-----------|
|Wrappped in `<` and `>`|Required command argument.|
|Wrapped in `[` and `]`|Optional command argument.|
|`|` in the argument|Or (for example, `<a|b>` is type in `a` or `b`).|
|`...` on the end of argument|Multiple values, semantics are usually described further.|


# Action command

Action **command** is responsible for providing *sub-commands* for **player recording**. It has *sub-commands* for recording a **player recording**, playing back **player recording**, stopping recording, and managing **client-side** player recordings.

For more information, see page about **[player recording](./Player-Recording)** and **[actors](./Actors)**.

## Recording player recordings

To record a player recording or stop recording, you would use following syntax of action **command**:

    /action record <filename> [x] [y] [z]

This will start recording **player recording** with name `<filename>`. You can also specify optionally `[x]`, `[y]` and `[z]` coordinates of **director block** to make it playback all **actors** except the one that has same `<filename>`. This is helpful if you want to be synchronize **player recording** with other **actors** from the same **director block**.

When you'll want to stop recording, you can either input the same command again, or use following *sub-command* of action **command**:

    /action stop

## Playing back player recording

To playback already recorded **player recording**, you would use following syntax of action **command**:

    /action play <filename> [name_tag] [model] [skin] [invincibility]

This will play a **player recording** with a *ghost actor*. If only `<filename>` specified, it will playback **player recording** with dummy **actor**. Otherwise it will play an **actor** with given `[name_tag]` name, **custom model** `[model`], `[skin`] and with `[invincibility]`. 

All of those arguments are strings, except `[invincibility]` flag. `[invincibility]` can be either `0`, `false` or `1`, `true`. By default it's `false`.

## Managing client loaded player recordings

Due to how **player recording** works, Blockbuster mod also provides some **commands** for managing **player recordings** in case if something unexpected may happen. Basically, to force unloading or reloading of **player recordings**.

You can request **player recording** from the server using this *sub-command* syntax:

    /action request <filename>

This will request a **player recording** from the server to be delivered on the client and saved for storage.

You can also clear loaded **player recordings** on the client. Simply invoke this *sub-command*:

    /action clear

# Director command

Director **command** starts, stops or toggles **director block** playback at specified coordinates. use following **command** syntax:

    /director <play|toggle|stop> <x> <y> <z>

The feedback message will be provided for every of these actions. If **command**, wouldn't be able to find a **director block**, it will inform you that there's no **director block** at given coordinates.

If you `play` while **director block** is already played, **command** will inform you that it's already played. If you `stop` **director block** which isn't playing, **command** will inform you that the **director block** isn't playing.

# Camera command

Camera **command** is a **client-side** command allows you to manage **camera** profile and its *camera fixtures*. This **command** has a lot of *sub-commands* which are covered below.

For more information, see page about **[camera](./Camera)**.

## Starting and stopping camera profiles

Camera **command** gives you ability to start or stop **camera's** playback (based on **camera's** profile *camera fixtures*). General syntax for starting and stopping a **camera** profile:

	/camera <start|stop>

## Saving and loading camera profiles

With camera **command** you can save and load camera profiles using following syntax of camera command:

	/camera <save|load> <filename>

For `/camera save`, the `<filename>` argument isn't required, as long as your currently bound camera profile has a filename (you saved it once by providing it `<filename>` argument, or created new **camera** profile with `/camera new` and specified `<filename>`). 

For example, if you saved your **camera** profile once with:

    /camera save test

Then you can omit `<filename>` argument, and type directly:

    /camera save

Your current camera profile will be saved to file named `test`.

If you'll specify the `<filename>` argument anyway, it will simply save your camera profile to another file, and next time you'll be saving to new `<filename>` if you'll omit `<filename>` argument.

## Clear camera profile

If you want to remove all *camera fixtures* from currently loaded **camera** profile, use following syntax of camera **command**:

	/camera clear

This will, however, won't change the `<filename>` of current **camera** profile.

## Creating a new camera profile

If you want not only clear the **camera** profile, but also rename it (see `/camera save` **command** above), you can use following syntax of camera **command** to clear and rename (i.e. create new **camera** profile):

    /camera new <filename>

This will create new **camera** profile with no *camera fixtures* and with different `<filename>`.

## Camera visual settings

Camera **command** also provides few commands for managing visual properties of the **camera** like *Field-Of-View* (FOV) and camera *roll*.

### Setting or getting FOV

To set camera FOV, you use following syntax of camera **command**:

    /camera fov <fov_angle>

Where's `<fov_angle>` is a floating point number. This number can be any number, however, I advice you to stay in the range between `10` and `170` degrees. Just experiment with inputing different numbers. By default, player has `70.0` degrees of FOV. For capturing machinima, I use mostly `50.0`. This **command** is similar to FOV slider in Minecraft's settings.

To get the value of your FOV, you would simply type in this **command**:

    /camera fov

### Setting or getting camera roll

Camera *roll* is rotation of the **camera** across Z-axis. Basically the same thing, as if you would roll on the floor (just try it out, you'll get what I mean). To set camera *roll* you would use this syntax of camera **command**:

    /camera roll <angle>

Positive `<angle>` will roll your angle clockwise. Negative `<angle>` is rolling counter-clockwise. `180.0` degree either way will flip your camera vertically.

To get the value of your camera roll, you would simply type in this **command**:

    /camera roll

### Reseting camera visuals

To reset **camera** FOV and *roll* to default values (which are `70.0` and `0.0` for FOV and *roll*, respectively), you simply input this **command** into the **command** line:

    /camera default

## Camera fixture management

There's lots of *sub-commands* for *camera fixture* management. Let's start off with adding *camera fixtures* to **camera** profile.

### Adding camera fixtures to camera profile

**Command's** syntax for adding *camera fixtures*:

	/camera add <idle|path|look|follow|circular> <duration> [values...]

The first argument is the type of *camera fixture* you want to add, second argument is the duration of *camera fixture* that you adding, and other are the values of *camera fixture*. 

For every type of *camera fixture*, there's different semantics for `[values...]` argument, but they're optional since all of these `[values...]` have default values. 

### Editing camera fixtures

Command's syntax for editing *camera fixtures*:

	/camera edit <index> [values...]

Again these `[values...]`, let's find out what do they mean. Every type of 
*camera fixture* have its own properties, like position. When you add or edit fixtures, *camera fixtures* have two input sources which they can use to extract required information: `[values...]` and player himself.

Only `circular` and `path` *camera fixtures* with edit **command** that actually use `[values...]`, other *camera fixtures* use only the player as an input source.

Here's the list of possible `[values...]` for *camera fixture* types:

* Circular fixture – `/camera edit <index> <distance> <circles>`, `<distance>` means how many blocks away to offset the circular motion from center point, and `<circles>` means for how many degrees to spin around the center point.
* Path fixture – `/camera edit <index> <point_index>`, where `<point_index>` is index of a point which you want to edit. Editing of a point involves player's position, rotation, **camera** *roll* and FOV.

### Removing camera fixtures

To remove the *camera fixture* from **camera** profile, simply use following camera **command** syntax:

	/camera remove <index>

### Moving camera fixtures

Let's say you want to move a *camera fixture* at the end or to beginning, then you'll need to use following camera **command** syntax:

	/camera move <from> <to>

The argument names are pretty self-explanatory. To move *camera fixture* from index 2 to beginning (index 0), you'll use following **command**:

	/camera move 2 0  

### Setting fixture's duration

To set *camera fixture's* duration, simply use following camera **command** syntax:

	/camera duration [index] [duration]

Duration of *camera fixture* is measured in ticks. 20 ticks is about 1 second (depending on the performance of the game, ticks might be skipped).

If you want to know the duration of current bound **camera** profile, simply invoke this **command** without arguments:

	/camera duration

If you want to know the duration of *camera fixture* in current **camera** profile, simply specify the index of *camera fixture*, and the **command** will output the duration of given **camera** fixture:

	/camera duration 0

### Configuring points in path fixture

There's only one type of *camera fixture* that requires more than just adding or editing itself, and it's the path fixture. Path fixture lets you create smooth **camera** movement, but to configure these paths you need to modify the points in the path.

The syntax of **command** to manage path points in path fixture is following:

	/camera path <fixture_index> [remove_point]

**Note**: you need to create path *camera fixture* first, before managing the 
path fixture.

If you'll provide only the `<fixture_index>` argument, the **command** will add a point to path fixture based on the player's position and rotation. If you'll provide also a `[remove_point]` argument, it will remove point from path fixture at given index.

#### Teleporting to camera fixture

Sometimes you may want to teleport to a *camera fixture*. This might be necessary to edit *camera's fixture* position or a point in the path fixture. You can use following camera **command** syntax to teleport to specific *camera fixture*:

	/camera goto <index> [progress]

`[progress]` is an optional argument that allows you to set progress for *camera fixtures* like circular or path. For example, if you want to teleportin the middle of the path or circular fixture, you can type this command:

	/camera goto 0 0.5

This *sub-command* will also apply *camera fixture's* FOV and *roll*.

# Model command

Model command is a **client-side** command which allows you to request models from the server, for example you added a model during the game and would like to load it now, or export an in-game mob model to JSON.

## Requesting models

To request models from the server, you simply type in the **command** line:

    /model request

There are no arguments for this **command**. When the models from the server has arrived on the client, **command** will inform how much models and skins have been downloaded from the server.

## Exporting models

To export a model from the game, you use following syntax of model **command**:

    /model export <mob_type>

You can cycle through available options for `<mob_type>` using "tab completion."

If the model was successfully exported, it will leave a message with the link to the exported **custom model** on your disk. Otherwise it may fail due to:

- Not a living mob type.
- IO error (not enough space, no permission to save file to the disk, etc.).

**Note**: this command isn't perfect and only suitable for exporting the general shape of the in-game model of simple mobs. You will likely want to edit the model in [model editor](https://mchorse.github.io/mcme/) to achieve desired result for your model.

# Morph command

Morph command is a **client-side** command which allows you to morph into different **custom models**. Use following **command** syntax:

    /morph <model> <skin>

You can use "tab completion" to cycle through `<model>` or `<skin>`. If command won't find requested model, it will inform you that `<model>` doesn't exist.

Player morphing is mostly used for aesthetic purposes and as a developing feature for my other mods. However, you can use it as you wish to use it. Even for role-plays or some other weird stuff you can come up with.

For more information, see page about **[custom models](./Custom-Models)**.

## Side note regarding string arguments 

All string arguments (`<filename>`, `<model>`, `<skin>`, etc.) can't have spaces! 

That's due to the fact how Minecraft's command handler parses arguments, so make sure that you name your `<model>`, `<skin>` or `<filename>` (whether it be **camera** profile or **player recording**) without spaces.