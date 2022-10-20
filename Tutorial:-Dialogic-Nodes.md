# Dialogic nodes

To make timelines work in your your game, there have to be Dialogic Nodes in the tree. You can either add a full scene (like the default one, that is used for `Play Timeline`), or integrate these nodes into your existing UI. 

## What is a dialogic node?

Many events have nodes that you need if you want them to actually affect the game: 

- **Text event:** DialogText, NameLabel, NextIndicator, InputHandler, TypingSound

- **Character event:** PortraitPosition, PortraitHolder

- **Choice event:** ChoiceButton, ChoiceSound

- **Background event:** Background

- **Text Input event:** TextInput

- **Style event:** Style

- **Sound event:** SoundPlayer

- **Musicevent:** MusicPlayer

Here are some things to know about dialogic nodes:

- Dialogic Nodes provide very different functionality. Because of that, they have very different properties. Learn more about each Dialogic Node by visiting it's documentation page (in editor).

- Some Dialogic Nodes use settings from the dialogic settings page. 
  A general rule-of-thumbs is that settings that should be the same for all instances of a dialogic node are usually a dialogic setting, while things that might change from node to node, are a property.

- Some Dialogic Nodes should only be added once per game (e.g. InputHandler, PortraitHolder), but others (e.g. Choice Buttons or PortraitPositions) you will probably want to have many of.

## Using dialogic nodes

You can add these nodes with the usual `Add Node` window.

It's not important where they are placed in the tree, as they will be recognized by a group they are automatically added to.

Some dialogic nodes require a somewhat special setup. For example the TpyingSound node expects to be the child of a DialogText node.

## Examples

You can find and use the example scenes in `addons/dialogic/Example Assets/Example-Scenes`. Just drag and drop them into your game or instance them at runtime.

## Testing

By default, the `Play Timeline` button uses the `DialogicDefaultScene.tscn` scene. You can specify a different scene to be used in the `Dialogic Settings > General`.
