# Dialogic 2

## What is dialogic?

The dialogic plugin allows to easily create in-game dialogs or visual novels with godot.

To do so it consists of multiple things:

1. An **event system** that is easy to extend (events are resources), and can load and save these events from a text format. It comes with over 20 events that can do most things you could want.

2. A **visual and text** editor built-in to godot to edit timelines that contain these events.

3. A collection of **ready-to-use custom nodes** that can display those events. You can use these to built your own designs or use one of the premade example scenes.

4. A **character system and editor** that allows to easily create characters with many portraits.

This only scratches the surface of what's possible though. Here is a small list of other things you can do:

- [Create events and timelines from code](https://github.com/coppolaemilio/dialogic/wiki/Creating-Timelines-In-Code)

- Use built-in "text actions" like [speed], [pause], [signal], [portrait]

- Easy-to-use variables

- Create a glossary with strings that can be hoverd to show information

- Translate dialogs in csv files

- Easily create custom events and display nodes

- Access most functionality from code e.g. `Dialogic.Portraits.change_portrait(Emilio, "happy")`, `Dialogic.Backgrounds.update_background("res://icon.png")`
