**←** Back to the [Helper methods](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods) overview article.

***

These helpers are located in the nested [`HHelpers.InputReading`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/T_com_tiberiumfusion_ttplugins_HarmonyPlugins_HHelpers_InputReading.htm) class and get information about the local player's input, such what `Keys` are currently held.

**All helper methods are `static`.**

***

### _Method_ `bool`[`IsKeyDown`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/M_com_tiberiumfusion_ttplugins_HarmonyPlugins_HHelpers_InputReading_IsKeyDown.htm)`(Keys key)`
Checks if the specified [`Keys`](https://docs.microsoft.com/en-us/previous-versions/windows/xna/bb197781(v=xnagamestudio.40))`key` is currently held down or not. Returns `true` if it is down, or `false` if it is up.

Example usage:
```C#
if (HHelpers.InputReading.IsKeyDown(Keys.A))
{
	Debug.WriteLine("The local player is holding down the A key");
}
```

### _Method_ `bool`[`IsKeyPressed`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/M_com_tiberiumfusion_ttplugins_HarmonyPlugins_HHelpers_InputReading_IsKeyPressed.htm)`(Keys key)`
Checks if the specified [`Keys`](https://docs.microsoft.com/en-us/previous-versions/windows/xna/bb197781(v=xnagamestudio.40))`key` was held down during the last update and is released in the current update. In other words, this will only return `true` for the single update cycle after the local player has released the key. Returns `true` or `false`.

Example usage:
```C#
if (HHelpers.InputReading.IsKeyPressed(Keys.A))
{
	Debug.WriteLine("The local player just pressed the A key");
}
```

### _Method_ `bool`[`IsKeyComboDown`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/M_com_tiberiumfusion_ttplugins_HarmonyPlugins_HHelpers_InputReading_IsKeyComboDown.htm)`(Keys baseKey, Keys modifierKey)`
Return `true` if the [`Keys`](https://docs.microsoft.com/en-us/previous-versions/windows/xna/bb197781(v=xnagamestudio.40))`baseKey` is currently held AND that the `modifierKey` is currently held down. Returns `false` otherwise. If [`Keys`](https://docs.microsoft.com/en-us/previous-versions/windows/xna/bb197781(v=xnagamestudio.40))`modifierKey` equals `Keys.None`, that part of the check is skipped, and this method becomes functionally equivalent to `IsKeyDown()`.

Example usage:
```C#
if (HHelpers.InputReading.IsKeyComboDown(Keys.A, Keys.LeftControl))
{
	Debug.WriteLine("The local player is holding down Ctrl+A");
}

```

### _Method_ `bool`[`IsKeyComboPressed`](https://www.tiberiumfusion.com/product/ttplugins/reference/latest/html/M_com_tiberiumfusion_ttplugins_HarmonyPlugins_HHelpers_InputReading_IsKeyComboPressed.htm)`(Keys baseKey, Keys modifierKey)`
Return `true` if the [`Keys`](https://docs.microsoft.com/en-us/previous-versions/windows/xna/bb197781(v=xnagamestudio.40))`baseKey` was just pressed (see `IsKeyPressed()`) AND that the [`Keys`](https://docs.microsoft.com/en-us/previous-versions/windows/xna/bb197781(v=xnagamestudio.40))`modifierKey` is currently held down. Returns `false` otherwise. If `modifierKey` equals `Keys.None`, that part of the check is skipped, and this method becomes functionally equivalent to `IsKeyPressed()`.

**TIP:** This is a good method for detecting if the user has just pressed a hotkey combo, such as Ctrl + A.

Example usage:
```C#
if (HHelpers.InputReading.IsKeyComboPressed(Keys.A, Keys.LeftControl))
{
	Debug.WriteLine("The local player just entered the Ctrl+A command");
}

```

***

**←** Back to the [Helper methods](https://github.com/TiberiumFusion/TTPlugins/wiki/Helper-methods) overview article.