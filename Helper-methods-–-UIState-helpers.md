**←** Back to the [Helper methods](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods) overview article.

***

These helpers are located in the nested [`HHelpers.UIState`](https://www.tiberiumfusion.com/product/ttplugins/reference/html/3008b026-1f99-6d17-7663-08185b6df63b.htm) class and provide information about how the local player is currently interacting with the ingame gui.

**All helper methods are `static`.**

***

### _Method_ `bool`[`IsLocalPlayerTypingInChat`](https://www.tiberiumfusion.com/product/ttplugins/reference/html/95d0a274-2cf0-d266-aa78-04b5533259a6.htm)`()`
Returns `true` if the local player is currently typing something in chat, returns `false` otherwise.

Example usage:
```C#
if (HHelpers.UIState.IsLocalPlayerTypingInChat())
{
	Debug.WriteLine("The local player is typing something in chat.");
}
```

### _Method_ `bool`[`IsLocalPlayerRenamingChest`](https://www.tiberiumfusion.com/product/ttplugins/reference/html/fcbde857-f049-1cf7-18e4-62dfdd35b0ff.htm)`()`
Returns `true` if the local player is currently renaming a chest, returns `false` otherwise.

Example usage:
```C#
if (HHelpers.UIState.IsLocalPlayerRenamingChest())
{
	Debug.WriteLine("The local player is renaming a chest right now.");
}
```

### _Method_ `bool`[`IsLocalPlayerEditingASign`](https://www.tiberiumfusion.com/product/ttplugins/reference/html/ce8cc2b4-7c87-9117-471e-e96afc89c805.htm)`()`
Returns `true` if the local player is currently editing a sign's text, returns `false` otherwise.

Example usage:
```C#
if (HHelpers.UIState.IsLocalPlayerEditingASign())
{
	Debug.WriteLine("The local player is editing some sign text.");
}
```

### _Method_ `bool`[`IsLocalPlayerTypingInASearchBox`](https://www.tiberiumfusion.com/product/ttplugins/reference/html/9b98afa7-ee4e-570a-22dd-bb46f29eaa78.htm)`()`
Returns `true` if the local player is currently typing something into a search box, such as the Bestiary's search box. Returns `false` otherwise.

Example usage:
```C#
if (HHelpers.UIState.IsLocalPlayerTypingInASearchBox())
{
	Debug.WriteLine("The local player is using a search box right now.");
}
```
### _Method_ `bool`[`IsLocalPlayerTypingSomething`](https://www.tiberiumfusion.com/product/ttplugins/reference/html/05faa273-85c0-7fa7-7791-7bb0dcfcced9.htm)`()`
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