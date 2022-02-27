To bring colors and textures to your objects, you need to use materials.
Materials contain information about the textures, effects, colors and so on.
Materials do not save textures, they just link them.
You can use multiple materials for any object.

# Creating Materials

To create materials, open the panel "Materials" in the trackmania addon panel,
if the panel is hidden, you can display & hide the sidebar with <kbd>N</kbd>.

Materials need to be linked to an existing nadeo material, in this case "platformy" is linked to the nadeo material "PlatformTech".

-   Name is the name of your material
-   Physics define how the car will react when driving on the surface,
-   Gameplay acts similar to physics, only available in trackmania2020.
-   Color defines the color for "CustomXXX" materials, also only for trackmania2020.

![material stuff](https://github.com/skyslide22/blender-addon-for-trackmania-and-maniaplanet/wiki/img/material_link.jpg)

For maniaplanet, you can also use custom textures, which are usually stored in titlepacks like the "RPG Titlepack". Here you need to define one DDS texture, like `Documents/Maniaplanet/Items/whatever/mytexture_D.dds` . Additionally, you need to specify a model:

-   <kbd>TDSN</kbd> Raw texture (\_D.dds, \_S.dds, \_N.dds)",
-   <kbd>TDOSN</kbd> TDSN + 1bit transparency (100% or 0%)",
-   <kbd>TDOBSN</kbd> TDSN + 256bit transparency (glass for example)",
-   <kbd>TDSNI</kbd> TDSN + glow, additional texture required: \_I.dds (does not emit light)",
-   <kbd>TDSNI_NIGHT</kbd> TDSNI, but only in night and sunset mood",
-   <kbd>TIAdd</kbd> Glowing 256bit transparency, only \_I.dds is used",

![material stuff](https://github.com/skyslide22/blender-addon-for-trackmania-and-maniaplanet/wiki/img/material_custom.jpg)

# Using the Materials

To use the created materials, you need to assign them to the object. Go to the right sidebar and click on the red material icon to display the materials tab of the current object. Now you can add material slots, not materials to the object. The material slots will contain the materials and also the assignments of the faces. To assign faces to a material slot, go in edit mode and select your faces, then select your material slot (material name) on the right side and press assign. In case you want to remove or change a material, the face assignments are not lost since the material slot holds them. You should avoid empty material slots, either add a material to it or remove it to avoid errors during export.

![material stuff](https://github.com/skyslide22/blender-addon-for-trackmania-and-maniaplanet/wiki/img/material_sidebar.jpg)
