Mods can integrate with Cheat Sheet via the API. Mods can integrate directly or through `Mod.Call`.

# Mod.Calls
Integrate using [the Mod.Call method](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content#call-aka-modcall-intermediate).

## HideHotbar
`Mod.Call` syntax: `"HideHotbar"`

Use this to hide the hotbar. Used mainly by HEROs Mod to allow both hotbars to hide each other. Can be called in-game

# Mod Reference
Integrate using [the reference method](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content#strong-references-aka-modreferences-expert). The `.dll` for this mod can be easily extracted by following the guide.

## CheatSheetInterface.RegisterButton(Asset<Texture2D> texture, Action buttonClickedAction, Func<string> tooltip)
Registers a button to be listed in the Mod Extension menu, allowing other mods to add cheats to cheat sheet.

## CheatSheetInterface.RegisterButton(CheatSheetButton csb)
Registers a button to be listed in the Mod Extension menu, allowing other mods to add cheats to cheat sheet. This uses the `CheatSheetButton` class.

## CheatSheetInterface.GetExtraAccessories(Player player)
Returns the number of extra accessories the specified player has.

## CheatSheetInterface.GetExtraAccessories(Player player)
Returns `IEnumerable<Item>` of the extra accessories the specified player has.

## CheatSheetInterface.GetEnabledExtraAccessories(Player player)
Returns `IEnumerable<Item>` of the extra accessories the specified player has up to the number enabled.

## CheatSheetInterface.GetExtraAccessory(Player player, int index)
Returns the extra accessory item at the given index. Returns null if the index is out of bounds.

## CheatSheetButton
A class to streamline integrating cheat buttons for the Mod Extension menu. Used in `CheatSheetInterface.RegisterButton`.