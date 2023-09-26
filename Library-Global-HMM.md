# HMM

The `HMM` library provides methods for getting data exported by Hedge Mod Manager.

Functions;
- `Dictionary<string, Dictionary<string, string>> GetModsDatabase()` - returns the current mods database as an INI dictionary.
- `List<Mod> GetMods()` - returns the current active mods from the mods database.
- `List<string> GetCodes()` - returns the current active codes from the mods database.
- `List<Mod> FindModsByName(string in_name)` - returns a list of active mods that contain the input string.