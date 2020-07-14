This section outlines the static helpers in [`HHelpers`](https://www.tiberiumfusion.com/product/ttplugins/reference/html/1dffc343-7d20-41a3-421a-6f02aa2332c6.htm) that are available to all plugins. Using helpers can simplify your code and improve compliance with [plugin security levels](https://github.com/TiberiumFusion/TTPlugins/wiki/Security-level-compliance).

**These sections only provide a brief overview of each helper and demonstrates how to practically use them.**
<br/>For complete technical information on any helper, click on its name to visit the TTPlugins technical reference site.

***

## Subsections
The `HHelpers` class is split into several sections (using nested classes) to improve organization. They are as follows:
* [Top-level helpers](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods-–-Top-level-helpers) - These are mostly methods which use Reflection to find, access, and manipulate types & members.
* [`AssetHandling` helpers](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods-–-AssetHandling-helpers) - These deal with XNA assets, such as `Texture2D`.
* [`StringDrawing` helpers](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods-–-StringDrawing-Helpers) - These assist in drawing text with ReLogic's subclassed `DynamicSpriteFont`s.
* [`InputReading` helpers](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods-–-InputReading-helpers) - These get information about the local player's input, such what `Keys` are currently held.
* [`UIState` helpers](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods-–-UIState-helpers) - These provide information about how the local player is currently interacting with the ingame gui.

**Click on a subsection to view its individual reference page.**

***

## Next
Read the [Security level compliance](https://github.com/TiberiumFusion/TTPlugins/wiki/Security-level-compliance) article to learn about plugin Security Levels and how to make your plugin compliant with them.