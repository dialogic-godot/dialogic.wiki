# Writing timelines in text format

Timelines are saved in a text format, which means that you can use any text-editing software to edit and create them. 

*Info: For dialogic to register your timeline file, it has to use the `.dtl` extension!*

## Usual events

Most events follow a shortcodes-like style:

```
[background path="res://icon.png" fade="1.0"]
```

The order of the parameters does not matter, but they have to be separated by at least one space. All parameters regardless of type have to be contained in double quotation marks.

To find all of the parameters you can use on each event, check out their documentation by searching for their class in the godot help or this documentation.

## Special events

Some events have a custom syntax, to make writing them easier. This includes:

- Character event: 
  `Join Emilio (happy) 3 [animation="bounce_in"`
  `Leave Emilio[animation="Bounce Out" length="0.3"]`
  `Update Emilio (exited) 4 [animation="Tada" wait="true" repeat="3" move_time="0.3"]`

- Text event: 
  `Emilio (exited): Hello and welcome!`

- Choice event:
  `- Yes [if MyAutoload.variable > 23]`

- Condition event: 
  `if {Player.Wisdom} > 3:`

- Set Variable event: 
  `VAR {MyVariable} += 10`

- Comment event:
  `# Todo: Finnish this!!!!`

To learn more about how to write these, you can visit each events documentation page.

## Indentation

Timelines use indentation to know what events belong to a choice or condition block. Every non-printable character at the start of a line counts as indentation, so you can use tabs or spaces. Only changes in indentation are considered, so it doesn't really matter how much you indent as long as you are consistent within one block.

*Note: There is currently a bug preventing spaces to count as valid indentation! TODO: remove if #1191 is fixed.*

## Example timeline

```
[background path="res://assets/backgroudns/dialogic_factory.png"]

Join Jowan 4
Jowan (exited): Hello and welcome to[portrait=confused]...[pause=0.5] Wait? What is this?

Join Emilio (happy) 1
Emilio: Well, this is is the example timeline.

Jowan: I thought this was a cool new feature?

Emilio: Nah, sorry.

Jowan (sad): It's okay.

# Some choices jump back to this
[label name="WhatAbout"]

Jowan (default): So what should this example be about?
- How to bake cookies
    Emilio (confused): Wait that hasn't to do with dialogic?!
    [jump label="WhatAbout"]

- How to reach the moon [if {Player.Name} == "NASA"]
    Jowan (angry): NASA! It's you again. This is for making dialogs!\
    Please ask someone else about the moon!.
    
    [jump label="WhatAbout"]

- How to write timelines in text format
    Jowan: Oh, well it's pretty intuitive.[pause= 0.2][portrait=questioning] I hope.
    
    Emilio: Let's hope it's easy as well.

[end_timeline]
```

*Note: There is currently a bug preventing spaces to count as valid indentation so to test this timeline you will have to convert them to tabs! TODO: remove if #1191 is fixed.*
