**Custom models** are JSON files (which have `json` file extension) from which  3D models are built in the game. These JSON files, **custom models**, are basically describe how the model will look in the game. Custom models can be used by **actors** and players (for morphing).

**Custom models** are constructed by Blockbuster and then passed to Metamorph (basically making them powered by Metamorph).

## Custom model storage

Custom models can be stored in two places on the disk:

- In Minecraft's `config` folder. Full path is `config/blockbuster/models`. These are called client models.
- In world save's `blockbuster/models` folder. These are called server models.

Both of those folders can contain **custom models** and they're should be created automatically after the first launch of Minecraft with Blockbuster mod installed. 

## Creating a custom model

To create a **custom model**, you can use this [web app](https://mchorse.github.io/mcme/). To add a **custom model** into the game, plese follow these simple steps:

- Create or download (basically acquire) a **custom model** in JSON format.
- Create a folder in one of desired locations above (for single player, you should preferably use Minecraft's `config` folder, for adventure maps, world save `blockbuster/models`) with the name of your **custom model** (choose a name with no spaces, and it must **lowercased**).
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

If you add skins if game is already up and running, you may want to execute `/model request` command to update skins (and also custom models). 

## Default custom models

By default, Blockbuster comes with three default **custom models**, `steve`, `alex` and `fred`. `steve` model looks exactly like Steve (no overlays, 64x32 skins), `alex` is Alex's model (3px wide arms, overlay layer, 64x64 skins) and `fred` is like `steve` but 64x64 (4px wide arms, overlay layer, 64x64 skins).

By default, it would probably will be sufficient to use these two models for the most cases. 

To add a skin for those two models you just follow steps from above, except acquiring and putting a **custom model** into the model folder, and using `steve`, `alex` or `fred` for model's folder name. Path examples:

- `config/blockbuster/models/steve/skins`
- World save's `blockbuster/models/steve/skins`
- `config/blockbuster/models/alex/skins`
- World save's `blockbuster/models/alex/skins`
- `config/blockbuster/models/fred/skins`
- World save's `blockbuster/models/fred/skins`

### Which default model to use?

It might seem confusing to choose a right model for a player skin from 3 models, but let me try to explain you which model to use (and where to put a skin):

* If you have 64x32 skin, you use `steve` and put the skin into `models/steve/skins`
* If you have 64x64 skin:
    * and you want your actor to have 3-pixel wide arms, you use `alex` and put the skin into `models/alex/skins`
    * and you want your actor to have 4-pixel wide arms, you use `fred` and put the skin into `models/fred/skins`

## Aftermath

For more information, see page about [actors](./Actors).