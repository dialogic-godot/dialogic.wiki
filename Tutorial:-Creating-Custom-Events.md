TODO: Update! 
# Creating custom events

Sometimes the dialogic built-in events cannot do what you want, or doing it would involve many similar events each time. Then it can be a good idea to create custom events. 

## What is an event?

First of all let's quickly discuss what an event is.

A dialogic event is a script that defines a new class inheriting DialogicEvent. This script will define how the event is represented in editor, how it is saved and also what it does during timeline execution (when the event is reached).

Many events have more parts then the core event script though. 

- **Subsystems:** 
  *Many events have subsystems that provide functionality. For example the `Subsystem_Portraits` manages portraits. You can access a subsystems methods from anywhere by calling `Dialogic.SubsystemName.method()` (e.g. `Dialogic.Portraits.move_portrait()`). 
  You can create your own Subsystem(s) to give new functionality to dialogic.*

- **Dialogic nodes:**
  *Many events have [dialogic nodes](./Tutorial:-Dialogic-Nodes). These can be placed in any scene and will be affected by the event execution. 
  You can create your own dialogic nodes for your event.*

- **Settings Editors:** 
   *Many events also have settings. Although it is a bit more work, you can create a settings editor and even settings in the character editor for your custom event.*

If possible all these parts should be in one single folder.

## Creating a custom event

To create a custom event, follow these steps:

1. Create a new folder in the custom-events folder, specified in the dialogic settings (General tab). 
   
   - *By default this points to `res://addons/dialogic_additions/Events` which doesn't yet exist, so you will need to create these folders too.*

2. Create a copy of `res://addons/dialogic/Resources/default_event.gd` and put it in the newly created folder.

3. Open the script. Now do a number of changes
   
   1. **Add a class name:**
      *It's recommended to follow the class_name style with something like `DialogicMyCustomEvent`.*
      
      ```gdscript
      @tool
      extends DialogicEvent
      class_name DialogicPrintEvent
      ```
   
   2. **Change the properties set in the `_init()`  method:**
      
      - *`event_name`, `event_color` , `event_category`  and event_sorting_index are used for the editor.*
      
      ```gdscript
      # SET ALL VALUES THAT SHOULD NEVER CHANGE HERE
      func _init() -> void:
         event_name = "Print"
         event_color = Color(1, 0.40887713432312, 0.69729828834534)
         event_category = Category.GODOT
         event_sorting_index = 4
      ```
   
   3. **Change the get_shortcode() method:**
      *The shortcode is used for saving in a shortcode format. Change the string it returns to something short and clear that is unique to your event (other dialogic shortcodes are "music", "jump", "call_node", etc.). See more on event saving below.*
      
      ```gdscript
      func get_shortcode() -> String:
          return "print"
      ```



Now it's time to work on the actual content of your event. Usually these are the steps to follow:

1. **Event settings (properties):**
    *Create variables at the top of the script that define your events settings. There is no limit to how complex your event can be, but if you want to share it or work in a team, of course simplicity is great.*
   
   ```gdscript
   # DEFINE ALL PROPERTIES OF THE (PRINT) EVENT
   var Text :String = ""
   var ShowInGame : bool = false
   ```

2. **Event execution:**
   *Now code the behaviour you want using the settings defined above. You can access the dialogic autoload with either `Dialogic` or `dialogic` it's the same. You can access subsystems with `Dialogic.SubystemName.method()`. If you use subsystems that are defined by other events, check if they exists with Dialogic.has_subsystem("SubsystemName").
   Call the finish() method if you want to continue with the next event.*
   
   ```gdscript
   func _execute() -> void:
       print(Text)
       if ShowInGame and Dialogic.has_subsystem('Text'):
           Dialogic.Text.update_dialog_text(Text)
       else:
           finish()
   ```

3. **Saving properties:**
   *To let dialogic know how and what variables to save, you need to edit the `get_shortcode_parameters()` method. Make the dictionary contain parameters you would like to type as keys and the names of the variables as values.*
   
   ```gdscript
   func get_shortcode_parameters() -> Dictionary:
       return {
           #param_name     : property_name
           "text"            : "Text",
           "ingame"        : "ShowInGame"
       }
   ```
   
   *This saved event might look like this: [print text="Debug print statement" ingame="True"]*

4. **Editor fields:**
   *Your event is now fully functional, but in the visual editor, it is still only blank. You will need to override the `build_event_editor()` method to define the fields/texts that will show on the event.
   This is done by calling some of these methods inside that function:*
   
   - add_header_label(@text, @condition)
   
   - add_header_edit(@property, @type, @text_left, @text_right, @settings, @condition)
   
   - add_body_edit(@property, @type, @left_text, @right_text, @settings, @condition)
   
   - add_body_line_break()
   
   *If you want to know more about these methods, read their documentation. All of the dialogic events are built this way, so just take a look at their scripts to get some inspiration on how to achieve different input fields.*
   
   ```gdscript
   func build_event_editor() -> void:
       add_header_edit("Text", ValueType.SingleLineText)
       add_header_edit("ShowInGame", ValueType.Bool, "(also show it in game:", ")", {}, "Text")
   ```
   
   *This event editor will consist of two fields, the second one only visible if any text is typed in the first.*



This is all very basic, but it should allow you to automate some of the annoying things. 



If you want to learn more about events, I strongly suggest looking at the built-in events and subsystems. Below are a few more notes on creating custom events.

---

---

### Saving events

Most events are saved in the shorctode-style. To do this, you only have to override `get_shortcode()` and `get_shortcode_parameters()`. 

It is possible to implement a custom syntax though. This is what the Text, Character, Variable and Condition events do. It's a bit more work, but can make writing timelines quicker. If you only use the visual editor there is no real use to doing this.

##### Implementing custom saving syntax

To implement a custom saving syntax you have to override these methods:

- to_text() -> String

- from_text(@string)

- is_valid_event(@string) -> bool

You can take a look at one of the mentioned events that does this to see how it's done.



### Subsystems, Custom settings & Dialogic nodes

##### Subsystems

A subsystem is a script that is added as a child of the Dialogic autoload and can be accessed like a property of that autoload (e.g. `Dialogic.Text.update_dialog_text()`). 

A subsystem script can inherit DialogicSubsystem and override multiple methods for loading, saving, pausing and unpausing everything related to your system. 

Usually it's a subsystem that communicates with the [dialogic nodes](./Tutorial:-Dialogic-Nodes). This is mostly done using groups. Here is a hypothetical example:

```gdscript
func update_my_dialogic_nodes(some_setting):
    for node in get_tree().get_nodes_in_group("dialogic_custom_nodes"):
        node.update_something(some_setting)
```

Look at the documentation of the DialogicSubsystem class or some of the default subsystems to learn more about subsystems. 



##### Custom settings

You can create a new settings tab. To do so, you have to create a control scene. This scene can implement the refresh() method. Remember that all scripts in this scene need to be in @tool mode. 

You should save settings in the ProjectSettings in the dialogic section:
`ProjectSettings.set_setting("dialogic/print/my_setting", value)`



##### Registering subsystems and custom settings

To register a subsystem or custom settings page you need an event. In that event's script, override the `get_required_subsystems()` method and return an array of dictionaries like this:

```gdscript
func get_required_subsystems() -> Array:
    return [
    {'name':'Print',
     'subsystem': get_script().resource_path.get_base_dir().plus_file('Subsystem_Print.gd'),
     'settings': get_script().resource_path.get_base_dir().plus_file('Settings_Print.tscn')
     },
     ]
```

- You can add multiple subsystems per event, although this is rarely useful

- "name" defines how to access the subsystem

- "subsystem" (optionally) should be the path to the subsystem script. Above you can see a method to make it load a script in the same directory.

- "settings" (optionally) allows to specify the path to the settings scene

- "character_main" (optionally) allows to specify the path to a scene that will be added as a tab on the character main settings (this is how typing sound and style tab are implemented there)


