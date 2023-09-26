# GameObject

Provides access to `hh::game::GameObject` from Sonic Frontiers.

Functions;
- `long GetGOC(Data* in_pGameObject, string in_name)` - returns a pointer to an instance of `hh::game::GOComponent` from the input game object by name.
- `T* GetGOC<T>(Data* in_pGameObject)` - returns a pointer to an instance of a struct from the [GOComponents](https://github.com/hedge-dev/HMMCodes/wiki/Library-Rangers-GOComponents) library.