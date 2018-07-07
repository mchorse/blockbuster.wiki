**Director block** is one of the main features in Blockbuster mod which helps you manage your **actor** cast. Without **director block**, you would have to create really complex redstone contraptions to start playback of your **actors** and keep them synchronized.

That's why our *R&D* department came up with such wonderful invention as **director block** which keep tracks of playing actors, and has outlets for redstone on such events as **director block** starts or stops playback.

For more information, see pages about **[actors](./Actors)**, **[commands](./Commands)** and **[items](./Items)**.

## Managing director block cast

To manage **director block** cast, you simply right click **director block**. **Director block** GUI will appear with two sections on the sreen:

- Bottom bar (replay manager) lets you see and manage the cast (selecting, adding, duplicating and removing replays).
- The rest of the screen (replay editor), contains fields to let you edit a selected replay.

To add a **replay** to **director block**, simply click on the `+` button in the replay manager, and start editing replay's properties. Here is an examination of every element in the replay editor.

### Left side

- `Recording ID` field allows you to edit player recording file which is going to be used for this replay's playback.
- `Name tag` field allows you to edit a name tag of a spawned *ghost actor*.
- `Invincible` checkbox allows you to make the actor invulnurable to most types of damage.
- `Invisible` checkbox allows you to make the actor invisible.
- `Fake player` checkbox allows you to choose using a fake player instead of a Blockbuster actor.

### Right side

- Gear icon button allows you to toggle the screen between replay editor and director block configuration panel.
- Director block icon button allows you to toggle visibility of the list of previously accessed director blocks and also remotely select those director block for editing.
- `Record` button will send you a message in the chat with a clickable command to start recording a **player recording** attached to this **director block**. Keep in mind, though, if you renamed `Recording ID` after clicking `Record` button, you'll have to click it again to generate a new command.
- `Edit record` button features integration with player recording editor, allowing you to quickly jump to the player recording and edit the actions of this replay. 

### Director block configuration

Besides editing individual replays, you can also edit options of current director block. 

- `Start command` and `Stop command` fields allows you to configure a command which will be executed on playback start or stop. If a field left blank, no command will be executed.
- `Disable states` checkbox allows you to disable change in director block states which prevents from triggering redstone outlets.
- `Loops` checkbox allows you to loop the playback of director block.
- `Hide during playback` checkbox allows you to make director block invisible once the playback of director block starts.

## Redstone outlets

On the west and east sides of **director blocks**, there are two icons of *play* (white triangle) and *stop* (white square). Both of those sides can power redstone contraptions. 

When a **director block** is playing, the *play* side will send redstone signal on the *play* side of **director block**. When **director block** isn't playing, it will send redstone signal on the *stop* side of the **director block**.

Keep in mind that there's always one side (*play* or *stop*) that sends redstone signal, most of the time, though, it's the *stop* side.