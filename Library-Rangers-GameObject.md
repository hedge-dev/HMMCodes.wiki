# GameObject

Provides access to `hh::game::GameObject` from Sonic Frontiers.

Functions;
- `GOComponent.Data* GetGOC(Data* in_pGameObject, string in_name)` - returns a pointer to an instance of `hh::game::GOComponent` from the input game object by name.
- `T* GetGOC<T>(Data* in_pGameObject)` - returns a pointer to an instance of a struct from the [GOComponents](https://github.com/hedge-dev/HMMCodes/wiki/Library-Rangers-GOComponents) library.

Types;
- `struct Data` - a struct representation of `hh::game::GameObject`.
  - Members;
    - `GameDocument.Data* pGameDocument` - a pointer to an instance of `app::GameDocument`.
    - `MoveArray<Memory.Pointer<GOComponent>> Components` - an array of pointers to `hh::game::GOComponent` instances.
    - `Helpers.UnmanagedString Name` - the name of this game object.
  - Functions;
    - `string ToString()` - returns the `Name` member.