**←** Back to the [Helper methods](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods) overview article.

***

These helpers are located in the nested [`HHelpers.UIState`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/T_com_tiberiumfusion_ttplugins_HarmonyPlugins_HHelpers_UIState.htm) class and provide information about how the local player is currently interacting with the ingame gui.

**All helper methods are `static`.**

***

### _Method_ `bool`[`IsLocalPlayerTypingInChat`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/M_com_tiberiumfusion_ttplugins_HarmonyPlugins_HHelpers_UIState_IsLocalPlayerTypingInChat.htm)`()`
Returns `true` if the local player is currently typing something in chat, returns `false` otherwise.

Example usage:
```C#
if (HHelpers.UIState.IsLocalPlayerTypingInChat())
{
	Debug.WriteLine("The local player is typing something in chat.");
}
```

### _Method_ `bool`[`IsLocalPlayerRenamingChest`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/M_com_tiberiumfusion_ttplugins_HarmonyPlugins_HHelpers_UIState_IsLocalPlayerRenamingChest.htm)`()`
Returns `true` if the local player is currently renaming a chest, returns `false` otherwise.

Example usage:
```C#
if (HHelpers.UIState.IsLocalPlayerRenamingChest())
{
	Debug.WriteLine("The local player is renaming a chest right now.");
}
```

### _Method_ `bool`[`IsLocalPlayerEditingASign`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/M_com_tiberiumfusion_ttplugins_HarmonyPlugins_HHelpers_UIState_IsLocalPlayerEditingASign.htm)`()`
Returns `true` if the local player is currently editing a sign's text, returns `false` otherwise.

Example usage:
```C#
if (HHelpers.UIState.IsLocalPlayerEditingASign())
{
	Debug.WriteLine("The local player is editing some sign text.");
}
```

### _Method_ `bool`[`IsLocalPlayerTypingInASearchBox`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/M_com_tiberiumfusion_ttplugins_HarmonyPlugins_HHelpers_UIState_IsLocalPlayerTypingInASearchBox.htm)`()`
Returns `true` if the local player is currently typing something into a search box, such as the Bestiary's search box. Returns `false` otherwise.

Example usage:
```C#
if (HHelpers.UIState.IsLocalPlayerTypingInASearchBox())
{
	Debug.WriteLine("The local player is using a search box right now.");
}
```

### _Method_ `bool`[`IsLocalPlayerTypingSomething`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/M_com_tiberiumfusion_ttplugins_HarmonyPlugins_HHelpers_UIState_IsLocalPlayerTypingSomething.htm)`()`
Returns `true` if the local player is typing something into any kind of gui textbox, including chat, chest names, sign text, and search boxes. Returns `false` otherwise.

**TIP:** This helper is a good way to detect if the local player is currently using some gui and should _not_ be triggering hotkey combinations.

Example usage:
```C#
if (HHelpers.UIState.IsLocalPlayerTypingSomething())
{
	// don't do hotkey checks
}
else
{
	if (HHelpers.InputReading.IsKeyComboDown(Keys.A, Keys.LeftControl)))
	{
		// do something
	}
}
```

***

**←** Back to the [Helper methods](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods) overview article.