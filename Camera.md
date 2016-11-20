This page contains everything you need to know about the **camera**. 

## Definitions

**Camera** is operated by player entity. Its responsibility is to show what the viewers should see on the screen. **Camera** has following attributes: 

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
- **Path** camera fixture – a *camera fixture* which consist from multiple points. Its moves from first point to the last point linearly for a given amount of *ticks* set by its *duration*.
- **Look** camera fixture – a static *camera fixture* which is always **looking** toward given entity.
- **Follow** camera fixture – a *camera fixture* which locks on the entity from specified angle and offset and keeps in that locked position for given *duration*. I like to call it... the *GoPro* fixture.
- **Circular** camera fixture – a *camera fixture* which works similar to those rotating car expo platforms on which cars are presented. Basically it rotates around given point always looking in the direction of that point.

## Managing camera profile and its fixtures

Most of these management stuff is covered in page about **[commands](./Commands)**. However, there are also different **camera** key bindings may be found in the Minecraft's `Options -> Controls`.

## Camera markers

**Camera marker** is a handy feature that helps you synchronize *camera fixture's* duration with **player recordings**. 

To use this feature, you need to start recording a **player recording** and press `Camera marker` key (which `V` by default). This will record how much ticks has passed since beginning and how much passed since the last *camera marker*. 

After pressing this key, you'll also see a message in the chat with information about recorded ticks.