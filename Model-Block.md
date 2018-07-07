**Model block** was added in Blockbuster `1.4.10`, and it can be used to place morphs registered or created by Metamorph (including Blockbuster's custom models) as the block.

You could use this capability to place decorations (such as statues, action figures, etc.), hold morphs in the hands or head slot (available only in 1.12.2 build) or even create full scale maps (OBJ).

Besides choosing morphs, model block allows you to edit basic model transformations such relative position, rotation and scale. It also supports editing of equipment slots.

To configure the model block, simply right click on it.

## How to put a custom model on head or in hand? (1.12.2 only)

In `1.12.2`, Forge introduced a pretty nice feature which allows modded items to have custom rendering (like in hand, on head or in inventory). This feature allowed me to make model block render in hands.

By default model block will be displayed as `fred` morph, but if you want to change the morph of this model block and use it as a cool hat or an epic sword, you need to follow these steps:

1. Put a model block on the ground
2. Pick a morph, and optionally configure transformations
3. Press the **Pick block** (which is middle mouse click) key while holding *Ctrl*.

That's basically it. However, the model might not look as you wanted it to appear, i.e. it's not positioned correctly, or slightly bigger/smaller. That's where model block transformations come in handy. Tweak the transformations and then pick the block again. Tweak it until you're happy with the result.