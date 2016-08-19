*Director block* is a special block, which comes with this mod that
responsible for managing the scene (like a real life director). Its purpose is to tie
actors together.

With the power of the *director block* you can playback all registered actors
together without having to setup big contraptions from redstone and command
blocks.

To register an actor to the *director block*, you should use *register item*. 
Right click on actor, to take a sample of entity's UUID onto *register item*, 
and then right click *register item* on the *director block*. If you have 
succesfully registered the actor, you'll get a message in the chat that 
actor was succesfully registered.

When you register your actors, you'll be able to use full the potential of 
*director block*. The recorded actors will be played when you'll start
recording another actor.

To playback the scene, you need to attach a *playback button* to *director block*. 
Simply right click *director block* while holding *playback button* in
your hand, and use the *playback button* (right click while holding *playback*
item), to playback the scene.

You can manage director block's cast by right clicking the director block, the
GUI will pop up. You'll see a scroll list with entries of registered entities,
their name, icon and two buttons for managing the entity (edit or remove). 
In previous version you would have to break the block to reset the scene.

By the way, all of these items are available in creative "Blockbuster" tab.

## Director map block

*Director map block* is another variation of *director block* designed for
adventure maps (cinematics FTW). It's just like *director block*, but functions
more as `/action play` command.

To register replay with *director map block* you need to open up the *director map
block*'s GUI (right click the block). Then input your new actor's recording id
(file name from which actor would be played), and press the "Add" button, after that
a new entry will appear in the scroll box below the "Add" button. 

You can edit the following actor's properties: name tag, recording id, skin and
invincibility.

When you'll register your actors, you can playback this block with playback
button (just as with regular *director block*). Redstone hooks are also
supported by *director map* block.

## Redstone Hooks

When the *director block* starts playing the scene, it emits a redstone signal on the
west side of the block (the side of the block where a play white triangle is
drawn). When the *director block* stops playing the scene, it emits redstone signal
on the east side of the block (the side of the block where a stop white square
is drawn).

This can be useful for resetting the scene. You might want to explode a TNT while
recording your scene, so to avoid tedious rebuilding, you can use stop hook
(when block stops playing) and attach redstone with command block that resets
the scene (using the `/clone` command, for example).

Or maybe you want start playing a tune, or summon some zombies when the director
starts playing, no worries, use the redstone play hook. 

## Attaching camera profile

When you attach *playback button* to *director block* you will see new (since 1.2) 
GUI with two fields "profile name" and "camera mode."

Those fields are allowing you to bind camera playback on *playback button* use. There 
are list and explanation for every camera mode:

* Do nothing – doesn't playbacks camera profile
* Play only – when you use the button, it starts current attached camera profile
* Load and play – when you use the button, client loads the camera profile that you specified in the "Profile name" field and playbacks it

Default camera mode is "Do nothing."