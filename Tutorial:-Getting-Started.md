# Getting started

## 1. Installation & activation

First of all, you should install dialogic. This can be done via the asset library or by downloading the latest release zip-file from github and extracting it to res://addons/dialogic. 

Once all the files are where they should be, you will need to enable the plugin under `Project > Project Settings` in the *Plugin* tab. Check the enabled button. 

It is recommended to restart godot after enabeling the plugin as there might be issues otherwise.

## 2. Meeting the editor

You can now access the dialogic interface by clicking the new tab at the very top (next to 2D, 3D, Script and AssetLib).

At the top you will always see the dialogic toolbar. 

It allows you

- to create new characters and timelines

- select a character or timeline from the recently used ones

- switch between the visual and text editor for timelines 

- play the active timeline

- access the dialogic settings page

- see the currently active version (and if it is outdated)

## 3. Creating a timeline

To create a timeline you press the `Add Timeline` button on the toolbar. You will need to select a folder to put the timeline in and enter a file name. Timelines will be saved as \*.dtl files.

Once you hit `Save`, you can start adding events from the panel at the right of the editor.

*Tip: You can learn more about each event and it's settings by right-clicking on an event and selecting `Documentation`.*

If you want, you can switch to the text editor by clicking on the `Text Editor` button in the toolbar. You can find out more about writing timelines in text format here: [Writing timelines in text format](./Tutorial:-Timeline-Text-Syntax).

You can test the timeline by clicking the `Play Timeline` button in the toolbar.

## 4. Creating a character

To create a new character press the `Add Character` button on the toolbar. 

As for timelines, you need to select the place to save to and a name. 

*Important: This name (without .dch) is what will be saved whenever you use that character in a timeline and what you will have to write when referencing the character (e.g. `Emilio: This is a text event.`, if the file is named Emilio.dch). So make sure to give it a good name. You can change the name that will actually be displayed in game as the `display_name` property.*

Once your character is created, you will see the character editor. This editor has 4 main sections:

- Character settings

- Portrait list

- Character preview

- Portrait settings

You can learn more about portraits, custom portraits and the character settings in this tutorial: *[Characters & Portraits](./Docs:-Characters-and-Portraits)*

## 5. Adding the dialog to your game

The last important step is to actually have this dialog show up in your game.

There are two things to do here:

1. **Add a dialogic display scene:**
   You can add one of the example display scenes from `res://dialogic/addons/Example Assets/Example Scenes`. The default one used when using the `Play Timeline` button is the `DefaultDialogNode.tscn`.
   
   Alternatively, you can create your very own display design. Learn more about this [here](./Tutorial:-Dialogic-nodes).

2. **Start a timeline:**
   If you have display nodes setup, you then can call `Dialogic.start_timeline(@path)` from anywhere in your game. @path needs to be the string path to your timeline or the already loaded timeline resource.

Congratulations! You now know the basics of dialogic. There is much more to learn though. Here is a list of tutorials you might want to explore next:

- [Writing timelines in text format](./Tutorial:-Timeline-Text-Syntax)

- [Characters and Portraits](./Docs:-Characters-and-Portraits)

- [Creating timelines in code](./Tutorial:-Creating-timelines-in-code)

- [Designing your own display scene](./Tutorial:-Dialogic-nodes)

- [Creating custom events](./Tutorial:-Creating-Custom-Events)
