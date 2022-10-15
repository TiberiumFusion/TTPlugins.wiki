**←** Back to the [Plugin class structure](https://github.com/TiberiumFusion/TTPlugins/wiki/Plugin-class-structure) article.

***

The [`HPlugin`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/T_com_tiberiumfusion_ttplugins_HarmonyPlugins_HPlugin.htm) base type provides several helpful members for you to use.

**These are all _instance_ members and thus are not available in your plugin's `static` stub patch methods.**

***

### _Method_ `void`[`CreateHPatchOperation`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/M_com_tiberiumfusion_ttplugins_HarmonyPlugins_HPlugin_CreateHPatchOperation_5.htm)`(string targetTypeFullName, string targetMethodName, string stubMethodName, HPatchLocation patchLocation, int patchPriority = -1)`
This is the most convenient overload of the method you must use to define [`HPatchOperation`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/T_com_tiberiumfusion_ttplugins_HarmonyPlugins_HPatchOperation.htm)s in your plugin. To learn about writing patch methods and defining patch operations, please refer to the [Writing stub patch methods](https://github.com/TiberiumFusion/TTPlugins/wiki/Writing-stub-patch-methods) article.

Parameters:
* `targetTypeFullName` - The full name of the `Type` that contains the target method. For example, `"Terraria.Player"`.
* `targetMethodName` - The name of the target method that will be patched. For example, `"UpdateEquips"`.
* `stubMethodName` - The name of the stub patch method _in the plugin class_ that will be patched onto the target method.
* `patchLocation` - A value from [`HPatchLocation`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/T_com_tiberiumfusion_ttplugins_HarmonyPlugins_HPatchLocation.htm), either `HPatchLocation.Prefix`, `HPatchLocation.Postifx`, or `HPatchLocation.Transpiler`. Determines whether your stub patch method will be applied as a prefix, postfix, or transpiler patch.

Example usage:
```C#
CreateHPatchOperation("Terraria.Player", "UpdateEquips", "MyPrefixPatch", HPatchLocation.Prefix); // MyPrefixPatch is a static method in the calling class
```

**This method has several overloads.** You can [view them all here](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/Overload_com_tiberiumfusion_ttplugins_HarmonyPlugins_HPlugin_CreateHPatchOperation.htm).

### _Property_ [`Assembly`](https://docs.microsoft.com/dotnet/api/system.reflection.assembly)[`PluginAssembly`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/P_com_tiberiumfusion_ttplugins_HarmonyPlugins_HPlugin_PluginAssembly.htm)
Gets the `Assembly` that contains your plugin class.

### _Method_ `byte[]`[`GetPluginAssemblyResourceBytes`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/M_com_tiberiumfusion_ttplugins_HarmonyPlugins_HPlugin_GetPluginAssemblyResourceBytes.htm)`(string resourceName)`
Gets the `byte[]` that constitutes an embedded assembly resource from your plugin's `PluginAssembly` property. This method is particularly useful under Security Level 3, which prohibits direct use of `Stream`s.

Internally, this method uses [`GetManifestResourceStream()`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.assembly.getmanifestresourcestream?view=netframework-4.5.2#System_Reflection_Assembly_GetManifestResourceStream_System_String_).

Example usage:
```C#
byte[] pngBytes = GetPluginAssemblyResourceBytes("CoolTerrariaDude.Plugins.MyCoolWeapon.WeaponSprite.png");
```

**TIP:** For information on how to use embedded resources, please refer to the [Embedding resources in your plugin](https://github.com/TiberiumFusion/TTPlugins/wiki/Embedding-resources-in-your-plugin) article.

***

**←** Back to the [Plugin class structure](https://github.com/TiberiumFusion/TTPlugins/wiki/Plugin-class-structure) article.