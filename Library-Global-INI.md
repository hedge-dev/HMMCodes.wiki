# INI

Provides methods for reading INI files.

Functions;
- `Dictionary<string, Dictionary<string, string>> Read(string in_path)` - returns an INI dictionary, where the key is the section name and the value is a dictionary containing key/value pairs of each entry.
- `T Parse<T>(string in_value, T in_defaultValue)` - returns a supported implicit managed type parsed from an INI value.