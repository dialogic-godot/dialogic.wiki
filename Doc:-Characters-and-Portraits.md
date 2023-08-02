# Characters and Portraits

The character editor allows to edit character resources (.dch). There are four sections in the editor:

- Character settings

- Portrait list

- Preview

- Portrait settings

## Character settings

The character resource has a number of settings:

- **Display Name:**
  *This string will be shown on the name label.*

- **Nicknames:**
  *These strings (comma separated) will also be considered for the `Autocolor names` option.*

- **Description:**
  *Does nothing. Could help you remember what this character was for.*

- **Default Portrait:**
  *The portrait that will be used if none is specified (for Character event Join mode or text effect [portrait]). This does not effect Text events without a portrait specified! In that case, there will just be no change.*

- **Portrait Settings:**
  *Scale, offset and mirror settings that will be applied to all portraits. Note that scale, offset and mirror can also be set individually per portrait.*

**<u>*Additional settings*</u>**

Some events add custom settings to characters. 

- **Sound Moods**:
  *A sound mood is a folder of sounds and a random one is played for each letter this characters says. You can have different sound moods on different portraits.*
- **Character Style:**
  *If you set a custom style, it will be used (shown and all other styles hidden) whenever this character is speaking.*

## Portrait list

The portrait list allows you to add portraits to your character. A portrait is a scene that will be instanced and moved around by dialogic when you use the Character event.

A character can have unlimited portraits, but each has to have a unique name.

You can

- add a new portrait by pressing the `Plus button`

- rename a portrait by double-clicking the item 

- import a folder of images as portraits by pressing the `Folder button`

- delete and duplicate portraits with the buttons on the item

By default a portrait uses the `DefaultPortrait.tscn` scene, which allows you to select an image in the `Portrait settings section > Image`.

You can select a custom portrait scene under `Portrait settings section > Scene`. Custom portrait scenes allow you to do all sorts of things including animated portraits. Learn more about how to create a custom portrait here: [Custom portraits](./Tutorial:-Custom-portraits)

## Preview

The preview shows the selected portrait (or nothing, if you don't have a portrait). You can switch between a `Full view` that will size the character so it's fully visible, and a `Real size` view that shows the character scaled as it will be in the game.  

## Portrait settings

The portrait section consists of multiple tabs with settings that allow you to edit the currently selected portrait.

For portraits with no custom scene selected this includes an image to display, as well as  a scale, offset and mirror option. These are additive to the main scale, offset and mirror. You can choose to ignore the main character scale to work around this. 

When you use a custom portrait you can override its exported variables here. 