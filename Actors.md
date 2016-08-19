Actors are the entities that you use to playback your actions. Actors, by
default, look like crash test dummies, but you may change their skin using the
*actor configuration* item. First you'll have to put some skins into the
`minecraft/config/blockbuster/skins` folder, and then you can select a skin from
this folder using the GUI. In this GUI, you can also change other properties such as
name, recording file name, skin and invincibility. 

To record the actor, you must attach it first to a *director block*, and simply
right click it (the actor), and start performing some sick movements. When you'll be done,
you need to stop the recording either by right clicking actor again or entering
`/action record` command with his recording id (actually, you can use any name for file, as long as you provide the first argument).

**For adventure maps makers**: you can put your skins into world's save folder
`blockbuster/skins` to transfer the skins with the map, but they won't work on 
dedicated servers.

**Limitations**: Blockbuster mod supports only 64x32 textured skins, for now.