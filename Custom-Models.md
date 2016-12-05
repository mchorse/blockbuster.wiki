**Custom models** are JSON files (which have `json` file extension) from which  3D models are built in the game. These JSON files, **custom models**, are basically describe how the model will look in the game. Custom models can be used by **actors** and players (for morphing).

## Custom model storage

Custom models can be stored in two places on the disk:

- In Minecraft's `config` folder. Full path is `config/blockbuster/models`. These are called client models.
- In world save's `blockbuster/models` folder. These are called server models.

Both of those folders can contain **custom models** and they're should be created automatically after the first launch of Minecraft with Blockbuster mod installed. 

## Creating a custom model

To create a **custom model**, you can use this [web app](https://mchorse.github.io/mcme/). To add a **custom model** into the game, plese follow these simple steps:

- Create or download (basically acquire) a **custom model** in JSON format.
- Create a folder in one of desired locations above (for single player, you should preferably use Minecraft's `config` folder, for adventure maps, world save `blockbuster/models`) with the name of your **custom model** (choose a name with no spaces, and preferably lowercased).
- Put this JSON file into created folder and rename it to `model.json`.
- If you're in the game, exit the world, and enter this world again.

For example, if I created a **custom model** named "Racoon," I would:

- Go to `minecraft/config/blockbuster/models` folder.
- Created folder named `racoon`.
- Put my JSON model there and rename it to `model.json`.

Now I'll have a `racoon` model in my game, but wait... what about my `racoon`'s skin?

## Custom model skins

**Custom models** may also have *skins*. By default, if no skin is specified for an **actor**, it will use default test crash dummy texture mapped to your **custom model**. To add a *skin* for a model, you have to:

- Create `skins` folder in your model's folder (for example, `config/blockbuster/models/racoon/skins` or world save's `blockbuster/models/racoon/skins`).
- Put there your PNG image skins.

This process assumes that you already put your **custom model** in the `config` or in the world save. Every skin you put there, will be available for that model only. If you'll have any issues with skin mapping, the problem is in the texture size (you should correct skin's image size to correspond with the **custom model**).

Blockbuster mod, by default, will create skins folders for default models `alex` and `steve`.

## Default custom models

By default, Blockbuster comes with two default **custom models**, `steve` and `alex`. `steve` model looks exactly like Steve (no overlays, 64x32 skins), and `alex` is Alex's model (3px wide arms, overlay layer, 64x64 skins).

By default, it would probably will be sufficient to use these two models for the most cases. To add a skin for those two models you just add your skins to these paths:

- `config/blockbuster/models/steve/skins`
- `config/blockbuster/models/alex/skins`

If you would like to publish these skins with the world save, you'll need to follow the instruction from above, except skip the part of acquiring a custom model, and with those paths in a world save:

- `blockbuster/models/alex/skins`
- `blockbuster/models/steve/skins`

## Aftermath

For more information, see page about [actors](./Actors).