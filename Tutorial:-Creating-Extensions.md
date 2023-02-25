# Creating Extensions

***Sometimes dialogic is just not enough***. Whether it's an event an editor a setting or a text effect that is missing: You can add it.
An extension is a folder that contains all the information about these things, so that dialogic can use it.
Extensions are very powerful. Actually just as powerful as dialogic built-in stuff (because it works exactly the same).

**Here are some things an extension can add:**
- main editors
- [events](#Custom-Events)
- [subsystems](#Custom-Subsystems)
- text effects / modifiers
- [settings pages](#Custom-Settings-Pages)
- character settings tabs
- layout presets
- [dialogic nodes](#Custom-Dialogic-Nodes)

## Getting started
The best way to create an extension is to use the extension creator in the dialogic settings (General tab). By clicking the `Create New Extension` button you can setup an extension folder and custom event script very quickly.

## The essential part: index.gd
The central piece of any extension is the `index.gd` script. It is the only thing your extension is required to have. It has to extend DialogicIndexer and can overwrite that classes methods to let dialogic know about what things to add.
For example this code registers a custom event:

```gdscript
func _get_events() -> Array:
    return [this_folder.path_join('event_print.gd')]

```
*Check out the DialogicIndexer's other methods to learn how to register other things.*

---

# Custom events

## What is an event?
A dialogic event is a script that defines a new class inheriting DialogicEvent. This script will define (a) how the event is represented in editor, (b) how it is saved and also (c) what it does during timeline execution when the event is reached.

Oftentimes events work together with subsystems.

## Your custom event
The Extension creator button should allow you to get a basic event script. It has already set some values for you.

These are the things you need to fill to make your event fully functional:
#### 1. Event settings:
All options of your event should be stored in variables. Define these at the top.
```gdscript
var print_text :String = ""
var in_game:bool = false
``` 

#### 2. Execution code:
Add whatever should happen when your event is reached in the `_execute()` method:
```gdscript
func _execute() -> void:
    print(print_text)
    if in_game and Dialogic.has_subsystem('Text'):
        Dialogic.Text.update_dialog_text(print_text)
    else:
        finish()
```
*The `finish()` method let's dialogic know to continue with the next event.*

#### 3. General settings:
In the `_init()` method you can set some base settings of your event:
```gdscript
func _init() -> void:
    event_name = "Printer"
    set_default_color('Color3')
    event_category = Category.Godot
    help_page_path = "localhost"
```

#### 4. Saving/Loading:
To implement shortcode saving, return a shortcode identifier in `get_shortcode()` and fill out `get_shortcode_parameters()`:
```gdscript
func get_shortcode() -> String:
    return "print"


func get_shortcode_parameters() -> Dictionary:
    return {
        #param_name 	: property_info
        "text"	        : {"property": "print_text", "default": ""},
        "ingame"        : {"property": "in_game",    "default": false},
    }
```
*The above event might be saved as `[print text="Some text to print" in_game="true"]`*
*You can implement a custom saving syntax by overriding `to_text() -> String`, `from_text(@string)` and `is_valid_event(@string) -> bool`. This is what the text-, character, choice, condition and variable events do so take a look at them if this is something you are interested in.*

#### 5. Editor fields:
Your event is now fully functional, but in the visual editor, it is still only blank. You will need to override the `build_event_editor()` method to define the fields/texts that will show on the event.
```gdscript
func build_event_editor() -> void:
   add_header_edit("print_text", ValueType.SingleLineText)
   add_header_edit("in_game", ValueType.Bool, "(also show it in game:", ")", {}, "!print_text.is_empty()")
```
*Other methods you can use are `add_header_label()`, `add_body_edit()` and `add_body_line_break()`. Most of these allow setting a condition as the last parameter, allowing for adaptive visibility. In the example above, the second field will only be visible if any text is typed in the first.*


If you want to learn more about events, I strongly suggest looking at the built-in events. 


---
# Custom Subsystems
## What is a subsystem?
A subsystem is a script that contains useful methods for game execution. Subsystems can be accessed as Dialogic.SubsystemName.method() when running the game. They should contain all of your extensions game code.
For example built-in subsystems include Text, Portraits, Choices, Audio, ... Their methods are used by the built-in events and can be used by your events as well. 

Additionally it's good if a subsystem manages dialogic nodes. This could be done like this:
```gdscript
func update_my_dialogic_nodes(some_setting):
    for node in get_tree().get_nodes_in_group("dialogic_custom_nodes"):
        node.update_something(some_setting)
```

## Your custom subsystem
A subsystem is a script inheriting `DialogicSubsystem`. It can override that classes methods.
The most important methods you might want to override are `clear_game_state()` and `load_game_state()` for saving and loading and `pause()` and `resume()` for pausing. 
If you want save-persistent data, store it in the `Dialogic.current_state_info` dictionary. 

---
# Custom dialogic nodes
## What are dialogic nodes?
[Dialogic node](./Tutorial:-Dialogic-Nodes) are nodes that in some way execute something visibly, logically or audibly.
They are generally managed by a subsystem and found because they are automatically added to a group. This makes sure it doesn't matter where in the scene tree they are and how many of them exist.

---
# Custom Settings Pages
An extension might want to add a dialogic settings editor. This is just a UI scene.
- settings are usually saved into the project settings in a subcategory of dialogic (e.g. `dialogic/myextension/setting`).
- you can override the `refresh()` and `_about_to_close()` methods.
- remember that all scripts in this scene must be in @tool mode.