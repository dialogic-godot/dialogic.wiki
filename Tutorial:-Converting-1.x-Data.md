## ⚠️⚠️⚠️ Both the converter as well as this tutorial are NOT up to date or tested recently. If you proceed, do it carefully!⚠️⚠️⚠️


The way timelines, characters, variables and settings are created and saved is very different in dialogic 2 compared to the 1.4.x version. 

There is a converter tool though, that allows to at least convert most of the data.

## How to convert

<u>*Attention: Converting data will make it incompatible with dialogic 1 versions. So please make a backup/copy before attempting conversion!*</u>

To convert, your dialogic data needs to be in `res://dialogic/` (as in 1.4.x). Then you can open the dialogic interface. Go to the settings and there open the `Dialogic 1 Converter` tab.

1. Press `Verify Files`. If you get error messages, try to fix the mentioned problems. Then press `Verify Files` again until your data is confirmed to be compatible.

2. Press `Begin conversion`.

## Known issues

Some things just can't be converted. This is because their concept has fundamentally changed in 2.0:

- **Themes:**
  *Themes as a dialogic resource have been removed. Instead you now can build your very own UI with the [Dialogic Nodes](./Dialogic nodes.md) or use/modify one of the pre-made scenes.*

- **Change scene event:**
  *The change scene event has been removed. You can instead use a signal or call node event to activate a method that contains `get_tree().change_scene("path/to/my/scene")`.*
