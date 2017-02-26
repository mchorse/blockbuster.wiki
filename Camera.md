This page contains everything you need to know about the **camera**. 

## Definitions

**Camera** is operated by a player. Its responsibility is to show what the viewers should see on the screen. **Camera** has following attributes: 

- Position in the world (`x`, `y` and `z`).
- Direction of look (`yaw` and `pitch`).
- Camera *roll*.
- Camera *Field-Of-View* (FOV).

**Camera profile** is a list of *camera fixtures*. They're saved on the server in world's `blockbuster/cameras` folder, and they can be loaded on the client.

**Camera fixture** is a building block in *camera profile* that defines how camera moves, where it looks and which camera *roll* and FOV it has. Basically, it defines behavior and properties of the **camera**. 

All of the *camera fixtures* have duration. Duration is measured in tick units. There are `20` ticks in one second. Ticks are also synchronized with **actors** frames (making it easy to set *camera fixture* duration to be in-sync with **actors**).

## Camera fixtures

There are several types of *camera fixtures* present in Blockbuster mod. To be exact, there are, in total, 5 types of *camera fixtures*:

- **Idle** camera fixture – a static *camera fixture* that stands still (i.e. idling).
- **Path** camera fixture – a *camera fixture* which consist from multiple points. It moves from first point to the last point for a given amount of *ticks* set by its *duration* and *interpolation* method.
- **Look** camera fixture – a static *camera fixture* which is always **looking** toward given entity.
- **Follow** camera fixture – a *camera fixture* which locks on the entity from specified angle and offset and keeps in that locked position for given *duration*. I like to call it... the *GoPro* fixture.
- **Circular** camera fixture – a *camera fixture* which works similar to those rotating car expo platforms on which cars are presented. Basically it rotates around given point always looking in the direction of that point.

## Camera profile representation

Blockbuster provides mechanism to visually represent *camera profile* in the world. Rendering can be toggled (shown or hidden), using `P` key (by default), initially it should be enabled, though. 

When you add a *camera fixture*, if you'll step backward, you should see a colored pixelated circle with a number inside it and a label `100t`, for example. The color of circle represents type of *camera fixture* (see definitions of colors below). The number inside of the circle indicates the index of the fixture in *camera profile*. And finally the label above states the duration of this *camera fixture* in ticks (thus `t` is for ticks).

* Teal (`#169E65`) – **idle** *camera fixture*
* Purple (`#6821AE`) – **path** *camera fixture*
* Deep pink (`#D92354`) – **look** *camera fixture*
* Light blue (`#4CB0F8`) – **follow** *camera fixture*
* Grass green (`#4CA13F`) – **circular** *camera fixture*

Since `1.4.7`, Blockbuster also renders indices of path points.

## Managing camera profile and its fixtures

Most of these management stuff is covered in page about **[commands](./Commands)**. However, there are also different **camera** key bindings may be found in the Minecraft's `Options -> Controls`.

## Path fixture interpolation

In `1.4.7` cubic *interpolation* for path fixture was added to Blockbuster. Cubic interpolation, in comparison to linear interpolation, produces smooth movement of the camera in terms of both position and rotation.

To change path fixture's *interpolation* method, you would use `/camera edit` command. To change path fixture's *interpolation* to cubic:

    /camera edit 0 cubic

To change path fixture's *interpolation* method back to default (i.e. linear), use the same command, replacing `cubic` with `linear`:

    /camera edit 0 linear

For more information, see **[commands](./Commands)** page.

## Precise camera positioning

Since `1.4.7`, 10 key bindings and 2 sub-commands were added for precise camera positioning. From those 10 keybindings, 6 are responsible for positioning across 3 axes in both directions (negative and positive), and 4 are responsible for camera yaw and pitch rotation (also in both directions).

By default those keys aren't configured, you'll have to configure them by yourself. Sub-commands, though, are covered in page dedicated to **[commands](./Commands)** (see `/camera step` and `/camera rotate`).

## Camera markers

**Camera marker** is a handy feature that will help you synchronize *camera fixture's* duration with **player recordings**. 

To use this feature, you need to start recording a **player recording** and press `Camera marker` key (which `V` by default). This will record how much ticks has passed since beginning and how much passed since the last *camera marker*. 

After pressing this key, and in consequent playbacks, you'll also see a message in the chat with information about recorded ticks.