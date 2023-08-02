# Layouts
A layout is the easiest way of executing your dialog in game; it is basically a scene that contains dialogic nodes. 
If you use `Dialogic.start()` a layout is automatically added to the scene tree (at the root level, so it doesn't matter where you call it from). You can either use a preset layout (that you can customize) or a custom scene for this. Which layout is added can be changed in the layout editor.

## Presets and customization
By default dialogic contains a couple of presets. It's important to understand that they are intended for different purposes and not all of them support all of dialogics functionality (e.g. the text-bubble preset doesn't allow portraits).

You can select a preset in the layout editor. Then you can customize some settings depending on the preset.


## Custom Layouts
The presets customization is of course limited and lacks a lot of possibilities. You can create your own layout scene either from scratch or by creating a copy of a customized preset.
You will need a small bit of knowledge about scenes and control nodes in godot to create a good layout scene. What makes a layout scene work is integrating [dialogic nodes](https://github.com/coppolaemilio/dialogic/wiki/Tutorial:-Dialogic-Nodes) and their settings. There is absolutely no need to add all dialogic nodes though, just the ones you want to use. If you want to instance a custom layout scene on Dialogic.start() and in the testing scene, make sure to select `Custom Mode` in the layout editor and choose your scene. 


## Using no layout
Actually using a layout scene is not necessary. You can add dialogic nodes directly into your scenes. In this case you should use `Dialogic.start_timeline()` instead of `Dialogic.start()`. 