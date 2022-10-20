# Creating timelines in code

As timelines and events are just resource, you can create new timelines in code.

```gdscript
var timeline : DialogicTimeline = DialogicTimeline.new()
Dialogic.start_timeline(timeline)
```

Of course the timeline created here doesn't contain events yet. To add events, you can do two things:

- create an array of **event resources**
  
  ```gdscript
  var events : Array = []
  var text_event = DialogicTextEvent.new()
  text_event.Text = "Hey, this was made in code!"
  text_event.Character = load("res://characters/Emilio.dch")
  events.append(text_event)
  
  var timeline : DialogicTimeline = DialogicTimeline.new()
  timeline._events = events
  # if your events are already resource, you need to add this:
  timeline._events_processed = true
  Dialogic.start_timeline(timeline)
  ```

- create an array of strings
  
  ```gdscript
  var events : Array = """
  Jowan (Surprised): Wow this is interesting!
  - Yes
      [background path="res://icon.png"]
      [wait seconds="1"]
      VAR MyAutoload.exitement += 20
  - No
      VAR MyAutload.exitement -= 10 """.split('\n')
  
  var timeline : DialogicTimeline = DialogicTimeline.new()
  timeline._events = events
  Dialogic.start_timeline(timeline)
  ```
  In this case you have to follow the syntax explained in [this tutorial](./Tutorial:-Timeline-Text-Syntax).

