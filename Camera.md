This page contains everything you need to know about the **camera**. 

## Definitions

**Camera** is operated by player entity. Its responsibility is to show what the viewers should see on the screen. **Camera** has following attributes: 

- Position in the world (`x`, `y` and `z`).
- Direction of look (`yaw` and `pitch`).
- Camera *roll*.
- Camera *Field-Of-View* (FOV).

**Camera profile** is a list of *camera fixtures*. They're saved on the server in world's `blockbuster/cameras` folder, and they can be loaded on the client.

**Camera fixture** is a building block in *camera profile* that defines how camera moves, where it looks and which camera *roll* and FOV it has. Basically, it defines behavior and properties of the **camera**.

## Camera fixtures

There are several types of *camera fixtures* present in Blockbuster mod. To be exact, there are, in total, 5 types of *camera fixtures*:

- **Idle** camera fixture – a static *camera fixture* that stands still (i.e. idling).
- **Path** camera fixture – a *camera fixture* which consist from multiple points. Its moves from first point to the last point linearly for a given amount of *ticks* set by its *duration*.
- **Look** camera fixture – a static *camera fixture* which is always **looking** toward given entity.
- **Follow** camera fixture – a *camera fixture* which locks on the entity from specified angle and offset and keeps in that locked position for given *duration*. I like to call it... the *GoPro* fixture.
- **Circular** camera fixture – a *camera fixture* which works similar to those rotating car expo platforms on which cars are presented. Basically it rotates around given point always looking in the direction of that point.

## Managing camera profile and its fixtures

Most of these management stuff is covered in page about **[commands](./Commands)**. However, there are also different **camera** key bindings may be found in the Minecraft's `Options -> Controls`.