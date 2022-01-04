This page describes how to load custom models into Blockbuster mod. Before reading this, you could try browsing through [Blockbuster models YouTube playlist](https://www.youtube.com/playlist?list=PLLnllO8nnzE93tlU-Wimcc8JChD7qS2kr), or watching [this](https://www.youtube.com/watch?v=NNvOdmWsd8I) video or [this](https://www.youtube.com/watch?v=XAo8k92nj1A) archived livestream.

## Where do models go?

All models that can be loaded by Blockbuster mod are stored in `.minecraft\config\blockbuster\models\`. Every folder with one of the model files (`model.json`, any `.obj` file, or any `.vox` file) is considered to be a **model folder**. 

If you don't know how to find this folder, instead of finding the `.minecraft` folder, you can open McHorse's mods configuration screen (by pressing `Ctrl + 0` in the world), select Blockbuster in the list on the left, and then click on `Open models...` button, and voilà!

### Nested folders

Nested folders are supported. You can put model folders, within other folders within `.minecraft\config\blockbuster\models\`, and they will be displayed in a **separate morph category** under Blockbuster's models (which is good for organization).

### Disable models

You can rename the model folder by adding two underscores, i.e. `__` in front of the model folder's name, and it will make Blockbuster ignore any model folder starting with `__`. Same works with nested folders, but all of the models within will be ignored.

## Supported formats

Blockbuster primarily supports three model formats:

- Blockbuster's model JSON format (`model.json` file)
- OBJ models (`.obj`)
- [MagicaVoxel](https://ephtracy.github.io/) models (`.vox`)

If you need to import Blockbench models, you can either export them as OBJs (following [this tutorial](https://www.youtube.com/watch?v=QdN4C3XFRDI)) or using my [Chameleon](https://www.curseforge.com/minecraft/mc-mods/chameleon-morph) mod (following [this](https://www.youtube.com/watch?v=97romIu2DGo) and [this](https://www.youtube.com/watch?v=CgHWIL6h1XU) tutorials).

## OBJ models

...

## MagicaVoxel models

[MagicaVoxel](https://ephtracy.github.io/) is a voxel editor. With it, it's much simpler to create dedicated Chisel&Bits looking models outside of Minecraft. It's a pretty intuitive tool (just like building in Minecraft) to create cubic models. Beside that, [polygonal models can be turned into voxel models](https://www.youtube.com/watch?v=HbXykw4OPcU) pretty easily.

MagicaVoxel models can be imported pretty easily into Blockbuster mod. All you have to do is to create a new folder in `.minecraft\config\blockbuster\models\`, and place there `.vox` file, and upon opening the morph picker, that model would be there. Alternatively, watch [basic](https://www.youtube.com/watch?v=RUcXH6dnpcQ) or [character](https://www.youtube.com/watch?v=Rbd8ubCSybQ) tutorial video(s).