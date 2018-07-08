**Custom models** are files in JSON format containing model information defined within JSON in a specific format (i.e. not every JSON file is a custom model). They allow you to change appearance of your actors which can come in handy. Besides that, custom models can be used for putting decorations or custom items thanks to [model block](./Model-Block).

Custom models also support OBJ (and materials) files for loading custom geometry.

## "I don't use custom models, but where do I put my player skins?"

If you're starting to work with Blockbuster mod, first thing you want to do is to setup an actor with a custom player skin, right? You might be confused about where to put your skin. `steve/skins`? `alex/skins` or `fred/skins`?

Well, here is a simple guide for you:

- If your skin is `64x64` pixels, then...
    - If your skin has 3 pixel wide arms, put your skin into `alex/skins`.
    - Else, put your skin into `fred/skins`.
- If your skin is `64x32` pixels, then put your skins into `steve/skins`.

## How to create custom models

Custom models can be created with in-game model editor.

## OBJ and materials

The way OBJ works with Blockbuster models is quite simple. OBJ and materials are only getting loaded if the model explicitly supports it. You must enable support for OBJ and material files (`.mtl`) in model editor (in the global options panel, there are two fields `Provides OBJ` and `Provides MTL`). 

Once the support is enabled, Blockbuster will try loading OBJ and MTL files, based on those options. OBJ and material files must be **exactly** named `model.obj` and `model.mtl` or otherwise it won't work.

Once OBJ data is loaded, Blockbuster will try to substitute existing limbs in the model file with meshes from OBJ. If limb's name, within custom model, matches a name of an object in OBJ, its data is getting used as a limb. 

Unfortunately, OBJ doesn't support an anchor points, so you'll have to specify an anchor point yourself in the model editor.

Also, if you're not using materials, then the OBJ objects **will share** the same texture, chosen in the morph menus or the default one, as the custom model.

### Autoloading of OBJs files

If you want to have maximum control over a model, you might want to have a `model.json` file, but those must be configured first, which might is longer. That's why there is a solution which allows you to omit `model.json` file for simple OBJ models.

The way this mechanism works is, it's internally creates a model from objects it found in the OBJ file, and then uses it as a regular model. This way you can kind of auto generate the `model.json` file, but also makes it easier to setup an OBJ model.

### More about materials

Material files support range of properties for materials, however, Blockbuster doesn't care much about all of them due to how Minecraft's rendering system works. It cares about few in particular. For every material, Blockbuster reads only following properties in material's definition:

- `Kd` – diffuse color of the material, if `map_Kd` isn't specified, then the mesh with this material becomes fully covered by this color.
- `map_Kd` – tells Blockbuster whether this material uses a texture. 
- `map_Kd_linear` (**non-standard** property) – tells Blockbuster to make the texture of this material smooth.

#### Material textures

Textures specified in materials are behaving differently from the main texture selected in morph picker. For every material, Blockbuster creates a folder within `skins/` folder where you can place a texture. The texture within a material folder should be called `default.png`. 

For example, if your OBJ has 3 materials named `a`, `b` and `c` which provide textures (`map_Kd` is present in material definition), then that's how the model's file structure should look like this:

    model.json
    model.obj
    model.mtl
    skins/
    |-- a/
        |-- default.png
        b/
        |-- default.png
        c/
        |-- default.png