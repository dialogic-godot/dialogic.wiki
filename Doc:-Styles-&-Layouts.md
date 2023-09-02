![header_style-editor](https://github.com/coppolaemilio/dialogic/assets/42868150/7da87848-c0fe-422a-aa5d-a5cbe7b1fe91)

<details open>
<summary>📜 Content</summary>

- [1. Styles & Layouts](#1-Styles--Layouts)
- [2. The style editor](#2-The-style-editor)
</details>

# 1. Styles & Layouts
- A **style** is a combination of a layout scene (preset or custom) and a set of settings. 
- A **layout** is a scene that can display dialog ingame.

Dialogic comes with some **preset layouts**, but you can create your own using DialogicNodes. Learn more about [custom layouts here](./Tutorial:-Dialogic-Nodes).

![grafik](https://github.com/coppolaemilio/dialogic/assets/42868150/d73c88f0-4b9a-4353-9341-90ba09dc3cf8)

*You can add more presets with extensions. Feel free to share cool layouts you've made via the [discord](https://discord.gg/2hHQzkf2pX).*

# 2. The style editor
The style editor allows you to create and edit styles. By default you only have the `Default` style that uses the VisualNovel layout.

<img src="https://github.com/coppolaemilio/dialogic/assets/42868150/fe9a9f3b-427b-4228-adf8-307ab913efcf" width="600"/>

### Style list
The style list section lets you:
- add new styles
- duplicate styles
- add a new style that inherits the current one
- delete styles
- mark the current style as default

### Changing the Layout
You can change the layout the current style uses by clicking `Change` next to the layout thumbnail. This will open a layout selection page:

<img src="https://github.com/coppolaemilio/dialogic/assets/42868150/33443793-10fa-4991-b9db-b2fa6fef356e" width="600"/>

- Select Custom will allow you to select a scene from your project
- Clicking a preset will show info about that preset and allow you to select it

*If your style inherits from another style, the layout is determined by the "parent"-style and cannot be changed.*

### Inheritance
You can set a style to inherit from another one. A style will inherit the layout and the settings from it's parent style.

### Settings
Layouts can expose settings to the editor. These can easily be changed for each style and allow customizing a style. The presets each come with different settings.