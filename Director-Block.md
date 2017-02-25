**Director block** is one of the main features in Blockbuster mod which helps you manage your **actor** cast. Without **director block**, you would have to create really complex redstone contraptions to start playback of your **actors** and keep them synchronized.

That's why our *R&D* department came up with such wonderful invention as **director block** which keep tracks of attached **actors**, *ghost actors*, and has outlets for redstone on such events as **director block** starts or stops playback.

For more information, see pages about **[actors](./Actors)**, **[commands](./Commands)** and **[items](./Items)**.

## Managing director block cast

To manage **director block** cast, you simply right click **director block**. **Director block** GUI will appear with two sections on the sreen:

- Left sidebar – contains a field for adding a *ghost actor*, scrollable **actor** cast and `Reset` button.
- Right panel – contains editable form of an **actor** replay, if an actor selected from sidebar's **actor** cast.

To add an **actor** to **director block**, you can either use *registering item* or use the field under "Director block" title. Simply enter `<filename>` of the **player recording**, press `Enter` key, select newly created *replay* (that's how stored **actors** called in **director block**), and start editing.

Right panel has the same fields as *actor configuration* GUI, but with an expansion of metadata fields like `Name` (`[name_tag]`), `Recording ID` (`<filename>`) and `Can be killed?` (`[invincibility]`). There are also buttons in the top section for several actions:

- `Detach` button is responsible for detaching an attached actor with *registering item*. Basically it will make this *replay* into a *ghost actor* *replay*.
- `Remove` button will remove this *replay* from **director block**.
- `Record` button will send you a message in the chat with a clickable a command to start recording a *ghost actor* attached to this **director block**. Keep in mind, though, if you renamed `Recording ID` after clicking `Record` button, you'll have to click it again to generate a new command.
- `Duplicate` button will duplicate currently selected replay and add it to the end. Very helpful for creating lots of replay entries with similar morphs.

Other than that, it's the same thing as using **commands**, but more convenient and friendly.

## Redstone outlets

On the west and east sides of **director blocks**, there are two icons of *play* (white triangle) and *stop* (white square). Both of those sides can power redstone contraptions. 

When a **director block** is playing, the *play* side will send redstone signal on the *play* side of **director block**. When **director block** isn't playing, it will send redstone signal on the *stop* side of the **director block**.

Keep in mind that there's always one side (*play* or *stop*) that sends redstone signal, most of the time, though, it's the *stop* side.