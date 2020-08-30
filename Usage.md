Download the zip under assets.

![](https://i.imgur.com/Ff1RXyx.png)

Right click, go to properties, and check unblock just incase.

![](https://i.imgur.com/OxG0B6i.png)

Now extract it and open the program.

![](https://i.imgur.com/vBUW8LJ.png)

## Extracting Collision

Select the "To Object" button which will turn a .kcl to a .obj file.

![](https://i.imgur.com/DTfoIYh.png)

Select your kcl. Then save it after as a .obj.

Open it in your desired 3d program. 3ds max and blender both work but any should be fine if they support .obj.

![](https://i.imgur.com/NzLOnax.png)

Materials are divided by the collision materials. They determine what material to use from the name. (COL_##, ## being the hex number)
You can assign these in your 3d program or done later from the importer GUI.

## Creating Collision

From Object option will create a new .kcl file from a .obj. 

Load the model you want to import into your 3d program (blender, 3ds max, etc). You want to make sure materials or the meshes (optional) are split how you want to map different collision materials to them. This could be things like floors, walls, the effects or sounds they make, etc. After that, export it as a .obj in your 3d program. For exporting, all you need is to have it triangulate. In blender, it is this setting.

![](https://i.imgur.com/m05fnho.png)

Select the button "From Object" and select your custom .obj.

A dialog will appear to configure the collision settings.

Here you can divide materials by either meshes or materials.

![](https://i.imgur.com/xnuXiVe.png)

Select your game preset and optionally your platform if you use the default preset instead. You can toggle the preset editor to select different materials supported by the included game presets.

![](https://i.imgur.com/Qa0Nc9f.png)

Click "Apply" and wait a few seconds for the process to finish. 
Now your collision should be created, save your .kcl file.