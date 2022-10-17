## TTPlugins Wiki

TTPlugins is the user plugin framework for Terraria Tweaker 2.3+. For a basic overview of this project, please see the [README](https://github.com/TiberiumFusion/TTPlugins/blob/master/README.md).

**This wiki is intended for plugin authors and explains how to write your own plugins.** TTPlugins and its integration with Terraria Tweaker 2 attempts to enable a low bar of entry to writing plugins. General competence in writing & understanding managed software is all you need to get started, but prior experience with the .NET ecosystem and the specific technologies used by Terraria and TTPlugins is highly recommended.

This wiki assumes you are familiar with the following:
* Version 5.0 of the C# language and the versions of the .NET Framework used by the software below
* Terraria Tweaker 2, which targets .NET Framework 4.5.2 and facilitates creating, managing, and applying your plugins
* Terraria itself, which targets the .NET Framework 4.0 Client Profile and is built upon XNA 4.0
* The disassembly tool of your choice, such as [ILSpy](https://github.com/icsharpcode/ILSpy)

***

### ◆ Main Topics
These articles cover the process for creating typical plugins, the framework available to plugin code, and some best practices.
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

***

### Technical reference
MSDN-style technical docs for TTPlugins can be found [here](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/N_com_tiberiumfusion_ttplugins_HarmonyPlugins.htm). Be warned, the descriptions & remarks are very limited, so this information may only be useful for understanding code layout and finding specific functions.
