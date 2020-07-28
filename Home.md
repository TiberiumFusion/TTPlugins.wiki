## TTPlugins Wiki

TTPlugins is the usercode plugin framework for [Terraria Tweaker 2](https://forums.terraria.org/index.php?threads/59796/). For a complete overview, please see the [README](https://github.com/TiberiumFusion/TTPlugins/blob/master/README.md).

This wiki is intended for plugin authors and explains how to write your own plugins. Example plugins, video tutorials, and reference material are all provided here.

**Please note: Pages are still being added to this wiki and not all information is complete.**

***

### ◆ Main Topics
These articles cover the process for creating typical plugins in rather complete detail. If you're just getting started and want a less information-dense version of this information, take a look at the video tutorials.
* [Creating a new blank plugin](https://github.com/TiberiumFusion/TTPlugins/wiki/Creating-a-new-blank-plugin)
* [Plugin class structure](https://github.com/TiberiumFusion/TTPlugins/wiki/Plugin-class-structure)
  * [Helpful inherited members](https://github.com/TiberiumFusion/TTPlugins/wiki/Plugin-class-structure-–-Helpful-inherited-members)
* [Writing stub patch methods](https://github.com/TiberiumFusion/TTPlugins/wiki/Writing-stub-patch-methods)
* [Using persistent savedata](https://github.com/TiberiumFusion/TTPlugins/wiki/Using-persistent-savedata)
* [Helper methods](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods)
  * [Top-level helpers](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods-–-Top-level-helpers)
  * [`AssetHandling` helpers](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods-–-AssetHandling-helpers)
  * [`StringDrawing` helpers](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods-–-StringDrawing-Helpers)
  * [`InputReading` helpers](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods-–-InputReading-helpers)
  * [`UIState` helpers](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods-–-UIState-helpers)
* [Security level compliance](https://github.com/TiberiumFusion/TTPlugins/wiki/Security-level-compliance)
* Diagnosing errors & debugging
* Useful patch targets

### ◆ Advanced Topics
* [Precompiling your plugin](https://github.com/TiberiumFusion/TTPlugins/wiki/Precompiling-your-plugin)
* [Developing with Visual Studio](https://github.com/TiberiumFusion/TTPlugins/wiki/Developing-with-Visual-Studio)
  * [Creating a project for your plugin](https://github.com/TiberiumFusion/TTPlugins/wiki/Creating-a-VS-project-for-your-plugin)
  * [Embedding resources in your plugin](https://github.com/TiberiumFusion/TTPlugins/wiki/Embedding-resources-in-your-plugin)
  * [Debugging with your plugin's source code](https://github.com/TiberiumFusion/TTPlugins/wiki/Source-code-debugging)

### ◆ Example Plugins
* [SinglePatchDemo](https://github.com/TiberiumFusion/TTPlugins/blob/master/ExamplePlugins/Simple/SinglePatchDemo.cs)
  * A basic plugin that increases player speed.
* [PersistentSavedataDemo](https://github.com/TiberiumFusion/TTPlugins/blob/master/ExamplePlugins/Simple/PersistentSavedataDemo.cs)
  * An "upgrade" of the SinglePatchDemo plugin. Gives the player a speed boost that can be controlled with ingame hotkeys and uses persistent savedata to save the speed boost intensity between Terraria launches.
* [PrecompiledPluginDemo](https://github.com/TiberiumFusion/TTPlugins/tree/master/ExamplePlugins/Simple/PrecompiledPluginDemo)
  * A basic plugin that increases player defense. This plugin is part of a Visual Studio project that demonstrates how to precompile plugins.
* [CompleteWeaponDemo](https://github.com/TiberiumFusion/TTPlugins/tree/master/ExamplePlugins/Advanced/CompleteWeaponDemo)
  * An advanced plugin that adds a new weapon (+ projectile) to Terraria, using embedded assembly resources. This plugin is precompiled with a Visual Studio project.

### ◆ Video Tutorials
_More video tutorials are coming soon and will be added over time._
* [Creating a Basic Plugin (Part 1: New Plugin from Scratch)](https://www.youtube.com/watch?v=zHvO8qw-p1Q) (10m:30s)
* [Creating a Basic Plugin (Part 2: Ingame Input and Persistent Savedata)](https://www.youtube.com/watch?v=dVP5g3cGY28) (14m:02s)

***

### Technical reference
MSDN-style technical docs for TTPlugins can be found [here](https://www.tiberiumfusion.com/product/ttplugins/reference/html/432f1745-05bc-1912-8400-537f02fafa44.htm). Be warned, the descriptions & remarks are pretty sparse, so this information may only be useful for understanding code layout and finding specific functions.

***

### Questions?
If you have a technical question about writing plugins or TTPlugins in general **that isn't answered in this Wiki**, please [start a conversation with me on TCF](https://forums.terraria.org/index.php?conversations/add&to=TiberiumFusion) or post in the [Terraria Tweaker 2 thread](https://forums.terraria.org/index.php?threads/59796/).