**Player recording** is the most important feature, *I tell ya*. It's as fundamental for you machinimas as breathing in real life (probably). 

**Player recording** is a file saved in the world save's folder `blockbuster/records` which contains information about player and his actions which can be played back. The extension of a **player recording** is a generic `*.dat` file extension, however, format of the **player recording** files is NBT (the format written by Notch, and used heavily by Minecraft for storing data on the disk). That means that you can browse the content of those files with app such as NBTExplorer.

Older versions of Blockbuster mod, stored their **player recordings** in binary format which isn't flexible and will likely cause incompatibilities between versions even with in a tiny change in the format.

## Data storage

Blockbuster mod records following player properties for every *frame*:

- Player's position (`X`, `Y`, `Z`) in the world.
- Player's motion (`MX`, `MY`, `MZ`), basically acceleration, used for elytra calculations mostly.
- Player's rotation (`RX` yaw, `RY` pitch, `RZ` yaw head).
- Mount's rotation (`MRX` yaw, `MRY` pitch).
- Player's fall distance (`Fall`).
- Player's active hand (`Hands`).

There are also some boolean flags that stored in the **player recording** for every *frame*:

- Is player is in air (`Airborne`).
- Is player flying elytra (`Elytra`).
- Is player is on the ground (`Ground`).
- Is player sneaking (`Sneaking`).
- Is player sprinting (`Sprinting`).

**Player recording** also supports some of the *actions* that can be done by player, but not all of them (so you're limited to doing following actions in your machinimas):

- Chat message – output some message in the chat.
- Breaking block – breaks block (like in creative).
- Drop an item action – drops an item. Happens when player presses `Q` key.
- Equip action – equips an item on a character (armor slots and hand slots).
- Interact block action – interacts with a block (push a button, flip the lever, etc.).
- Morph action – morphs into `<model>` and `<skin>`. Happens when player uses `/morph` **command** during recording.
- Mounting action – mounts an entity.
- Place block action – places a block in the world.
- Shoot arrow action – shoots an arrow.
- Swipe action – happens when player places a block, breaks a block, attacks or just left clicks.

For every **player recording** *frame*, it also stores an *action*, if there any. Otherwise, nothing is being stored.

## Playing and recording player recordings

To record a **player recording** you can use:

- `/action record` **command**.
- Interact with attached **actor** to **director block** while holding no items.

To playback a **player recording** you can use:

- `/action play` **command**.
- Use an attached *playback button* to **director block**.

For more information, see pages about **[actors](./Actors)**, **[commands](./Commands)** and **[items](./Items)**.