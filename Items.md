This page covers all items Blockbuster mod adds in the game. All these items are available in the Blockbuster's creative tab. There are 5 items, in total, available in this mod.

### Actor Configuration Device

*Actor configuration device* has only one function. Its function is to allow users to manage visual properties of an **actor**. Use this item on an **actor** to bring up an *actor configuration* GUI.

With this GUI, you can change **actor's** outer look using morph picker and visibility. Keep in mind, when an **actor** is attached to **director block**, those visual properties should be rather changed in **director block** GUI and not in *actor configuration* GUI (because visuals will be overwritten on the next **director block** playback).

### Actor Spawn Egg

As any monster spawn eggs, actor spawn egg spawn a default **actor** with `steve` custom model and default test dummy skin.

For more information, see page about **[actors](./Actors)**.

### Director Block

Director block is a special block which is responsible for organizing the actor crew.

For more information, see page about **[director blocks](./Director-Block)**.

### Playback Button

*Playback button* is an item which is responsible for toggling playback of **director block** to which it is attached. It also starts **camera profile**, depending on its options.

To attach a *playback button* to **director block**, you need to right click on **director block** while holding a *playback button* in your hand, a GUI will appear where you can set a camera mode for *playback button*.

Currently supported camera modes:

- `Do nothing` – only toggles playback of attached **director block**.
- `Plays camera` – plays currently loaded **camera** profile.
- `Load and play camera` – loads (if needed) and plays a **camera** profile specified in the `Profile filename` field above the `Camera mode` field.

You can use "tab completion" for `Profile filename` field.

When you use (right click) *playback button*, it will start director block's playback and, depending on the camera options, bound camera profile playback. If you sneak while using *playback button*, it will **teleport you** on attached director block (very handy feature if you have multiple director blocks pretty far apart).

### Registering Device

*Registering device* is an item which is responsible for attaching **actors** to attached **director block**. *Registering device* item texture is a reference to Futurama's career chip tool.

To attach a **director block** to *registering device*, you simply use *registering item* on a **director block**. From then, you can use this item on **actors** to attach them to attached **director block**.

Since `1.4.7`, an attached *registering device* item can be use to open **director block** GUI. This very useful and makes managing replays in **director block** much easier.