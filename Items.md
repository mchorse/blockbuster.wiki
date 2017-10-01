This page covers all items Blockbuster mod adds in the game. All these items are available in the Blockbuster's creative tab. There are 5 items, in total, available in this mod.

### Actor Configuration Device

*Actor configuration device*'s function is to allow users to manage visual properties of an **actor**. Use this item on an **actor** to bring up an *actor configuration* GUI.

With this GUI, you can change several **actor's** properties such as morph, rotation angle, visibility and you can also *freeze* an **actor** (i.e. make static, not affected by motion). 

**Keep in mind**, when an **actor** is attached to **director block**, those visual properties should be rather changed in **director block** GUI and not in *actor configuration* GUI (because visuals will be overwritten on the next **director block** playback).

So it's useful only if you're making an actor as a decoration (i.e. statue or something more sophisticated using OBJ models).

### Actor Spawn Egg

As any monster spawn egg, actor spawn egg spawns a default **actor** `steve` with crash test dummy skin.

For more information, see page about **[actors](./Actors)**.

### Director Block

Director block is a special block which is responsible for organizing the actor crew.

For more information, see page about **[director blocks](./Director-Block)**.

### Playback Button

*Playback button* is an item which is responsible for toggling playback of **director block** to which it is attached. If Aperture is present, it may also start a **camera profile**, depending on its configuration.

To attach a *playback button* to **director block**, you need to right click on **director block** while holding a *playback button* in your hand. It will be attached to the **director block**.

If Aperture is present, a GUI will appear, when you're attaching a *playback button* to a **director block**, where you can set the camera mode for *playback button*.

Currently supported camera modes:

- `Do nothing` – only toggles playback of attached **director block**.
- `Plays camera` – plays currently loaded **camera** profile.
- `Load and play camera` – loads (if needed) and plays a **camera** profile selected by the user in the scroll list.

When you use (right click) *playback button*, it will start director block's playback and, depending on the camera options described above. 

Also, if you sneak while using *playback button*, it will **teleport you** to the nearest availble space near attached director block (very handy feature if you have multiple director blocks pretty far apart). It's configurable and can be disabled in mod options.

### Registering Device

*Registering device* is an item which is responsible for attaching **actors** to attached **director block**. *Registering device* item texture is a reference to Futurama's career chip tool.

To attach a **director block** to *registering device*, you simply use *registering item* on a **director block**. From then, you can use this item on **actors** to attach them to attached **director block**.

Since `1.4.7`, an attached *registering device* item can be use to open **director block** GUI. This very useful and makes managing replays within **director block** much easier.