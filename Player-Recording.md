**Player recording** is the most important feature of Blockbuster mod. It's as fundamental for you machinimas as breathing in real life. 

**Player recording** is a file saved in the world save's folder `blockbuster/records` which contains information about player and his actions which can be played back. The file extension of a **player recording** is a generic `*.dat` file extension, however, the format of the file is gzipped [NBT](http://minecraft.gamepedia.com/NBT_format). You can browse the content of those files with app such as NBTExplorer.

Older versions of Blockbuster mod (prior `1.4`), stored their **player recordings** in binary format which wasn't flexible and caused incompatibilities between versions even with tiny changes to the format.

You should read first secion of this page, because second section (`Data storage`) is a technical documentation. You probably won't need to know how data is stored, however, make sure to check out **[actions](./Actions)** page, if you're planning to use `/record add` command.

## Playing and recording player recordings

To record a **player recording** you can use:

- `/action record` **command**.
- Press `Record` button in **director block** GUI, open up chat and press `click here` label.

To stop recording you can use:

- `/action stop` **command**.
- The same `click here` label in the chat you used to start recording

To playback a **player recording** you can use:

- `/action play` **command**.
- Use an attached *playback button* to **director block**.

For more information, see pages about **[actors](./Actors)**, **[commands](./Commands)** and **[items](./Items)**.

## Data storage

Every **player recording** has a root tag compound with some meta information and the actual recorded data. 

- `Version` (short) – version of **player recording** file format. Will be used in future to fix or read older **player recordings**. Currently it's always `131`, and Blockbuster doesn't really use this property, yet.
- `Delay` (byte) – delay in ticks between frames. It let's Blockbuster mod how fast to playback this **player recording**. You can change this value by changing the `Recording delay` mod option. `1` is 20 frames recorded per second, `2` is 10 frames recorded per second, `3` is about 6 frames recorded per second, and so on. Bigger the number, it will take less space for player recording. Unfortunately, anything above `2` is unusable, since there's no interpolation (*coming soon...*).
- `PreDelay` (int) – an artificial delay before player recording is getting played back.
- `PostDelay` (int) – an artificial delay after pre-delay and playback of the player recording. This creates a pause in the end before actor disappears.
- `PlayerData` (compound tag) – NBT data of a player recorded when player recorded this player recording
- `Frames` (list of compound tags) – contains actually recorded data for every frame.

### Frames list

Frames list consist out of compound tags which for every entry (compound tag) stores information about *frame*. **Frame** consist out of basic properties which are being injected into actor during playback.

Here are all properties which are stored inside one *frame*:

- `X`, `Y`, `Z` (float) – position in the world
- `MX`, `MY`, `MZ` (float) – motion (used for elytra)
- `RX`, `RY`, `RZ` (float) – rotation (yaw, pitch and yaw head respectively)
- `MRX`, `MRY` (float) – mount's rotation (present only if the player was riding)
- `Fall` (float) – fall distance
- `Airborne` (boolean) – in air?
- `Elytra` (boolean) – using elytra?
- `Ground` (boolean) – on ground?
- `Sneaking` (boolean) - is sneaking?
- `Sprinting` (boolean) – is sprinting?
- `Hands` (byte) – active hand indicator
- `Action` (list of compound tags) – stores list of compound tags for every *action* present (along with type and its own data in compounds)

For every **player recording** *frame*, it also stores an *action*, if there any. Otherwise, there's no `Action` compound tag. Every *action* stores its data and type:

- `Type` (byte) – type of the action

For more information about data structure for every action, take a look at page about **[actions](./Actions)**.