This mod provides following commands, this section is detailed documentation 
of these commands.

# Action command

Action command records player's actions to given file, or playbacks recorded 
player's actions from file with optionally specified name tag, skin name and 
invulnerability flag. General command's syntax:

	/action <play|stop> <record_name>

Alternative command's syntax for `/action play`:

	/action play <record_name> [custom_name] [skin_name] [is_invulnerable] 

`[is_invulnerable]` is a flag, it's either 1 (for) or 0.

# Director command

Director command plays or stops director (or director map block) at specified 
position. Command's syntax:

    /director <play|stop> <x> <y> <z>

# Camera command

**Attention**: camera command is a client-side command. Don't use it in command 
blocks.

Camera command allows you to manage camera profile and its camera fixtures. 
This command has a lot of sub-commands which are covered below.

## Starting and stopping camera profiles

Camera command gives you ability to start or stop camera's playback (based on 
camera's profile fixtures). General syntax for starting and stopping camera 
profile:

	/camera <start|stop>

Alternatively you can use the default key bindings `Z` (for starting the camera) 
and `X` (for stopping the camera).

## Saving and loading camera profiles

With camera command you can save and load camera profiles using following syntax 
of camera command:

	/camera <save|load> <filename>

For `/camera save`, the `<filename>` argument isn't required, as long as your currently 
bound camera profile has a filename (you saved it once by providing it `<filename>` argument, or created new camera profile with `/camera new`). 

For example, if you saved your camera profile once with:

    /camera save test

Then you can omit `<filename>` argument, and type directly:

    /camera save

Your current camera profile will be saved to file named `test`.

If you'll specify the `<filename>` argument anyway, it will simply save your camera 
profile to another file, and next time you'll be saving to new `<filename>` if you'll 
omit `<filename>` argument.

## Clear camera profile

You might want to remove all fixtures from currently loaded camera profile. To 
remove all fixtures, use following syntax of camera command:

	/camera clear

## Creating a camera profile

If you want not only clear the camera profile, but also rename it (see `/camera save` 
command above), you can use following syntax of camera command to clear and rename (i.e. 
create new camera profile):

    /camera new <filename>

This will create new camera profile with no fixtures, and different filename.

## Camera fixture management

There's lots of sub-commands for camera fixture management. Let's start off with 
adding camera fixtures to camera profile.

### Adding camera fixtures to camera profile

Command's syntax for adding camera fixtures:

	/camera add <idle|path|look|follow|circular> <duration> [values...]

The first argument is the type of fixture you want to add, and second one is the 
duration of camera fixture that you adding, and sets the values of camera fixture. 
For every type of fixture, there's different requirements for `[values...]` argument,  
but they're optional since all of these `[values...]` have default values. 

See "Editing camera fixtures" section for more information about these `[values...]`. 

### Editing camera fixtures

Command's syntax for editing camera fixtures:

	/camera edit <index> [values...]

Again these `[values...]`, let's find out what do they mean. Every type of 
commands have its own properties, like position. When you add or edit fixtures, 
fixtures have two input sources which they can use to extract required information: 
`[values...]` and player himself.

Only `circular` command actually uses `[values...]`, other fixtures use only 
the player as input source.

So there's the list of possible `[values...]` for fixture types:

* Circular fixture – `/camera edit <index> <distance> <circles>`, `<distance>` 
  means how many blocks away to offset the circular motion from center point, 
  and `<circles>` means for how many degrees to spin around the center point.

### Removing camera fixtures

To remove the camera fixture from camera profile, simply use following camera 
command syntax:

	/camera remove <index>

### Moving camera fixtures

Let's say you want to move the camera fixture at the end or to beginning, then 
you'll need to use following camera command syntax:

	/camera move <from> <to>

The argument names are pretty self-explanatory. To move fixture from index 2 
to beginning (index 0), you'll use following command:

	/camera move 2 0  

### Setting fixture's duration

To set camera fixture's duration, simply use following camera command syntax:

	/camera duration [index] [duration]

Duration of camera fixture is measured in milliseconds. 1000 milliseconds is 
basically 1 second.

If you want to know the duration of current bound camera profile, simply 
invoke this command without arguments:

	/camera duration

If you want to know the duration of camera fixture in current camera profile, 
simply specify the index of camera fixture, and the command will output the 
duration of given camera fixture:

	/camera duration 0

### Configuring points in path fixture

There's only one type of camera fixture that requires more than just adding 
or editing itself, and it's the path fixture. Path fixture lets you create 
smooth camera movements, but to configure these paths you need to modify the 
path itself.

The syntax for managing path points in path fixture is following:

	/camera path <fixture_index> [remove_point]

**Note**: you need to create path camera fixture first, before managing the 
path fixture.

If you'll provide only the `<fixture_index>` argument, the command will add a 
point to path fixture based on the player's position and rotation. If you'll 
provide also a `[remove_point]` argument, it will remove point from path 
fixture at given index.

#### Teleporting to camera fixture

Sometimes you may want to teleport to a camera fixture. You can use following 
camera command syntax to teleport to specific camera fixture:

	/camera goto <index> [progress]

`[progress]` is an optional argument that allows you to set progress for 
fixtures like circular or path. For example, if you want to teleport in the 
middle of the path or circular fixture, you can type this command:

	/camera goto 0 0.5

## Side note regarding string arguments 

All arguments (file name, actor's custom tag name, and actor's skin) can't
have spaces. That's due to the fact how minecraft's command handler parses
arguments.