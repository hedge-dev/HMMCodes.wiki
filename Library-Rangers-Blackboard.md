# Blackboard

Provides access to `app::player::Blackboard` from Sonic Frontiers.

Functions;
- `long GetBlackboardContent(Data* in_pBlackboard, string in_name)` - returns a pointer to a class that inherits `app::player::BlackboardContent` obtained by the input `Blackboard.Data` struct by name.
- `T* GetBlackboardContent<T>(Data* in_pBlackboard) where T : unmanaged` - returns an unsafe pointer to a `BlackboardContent` struct obtained by the input `Blackboard.Data` struct.
- `Data* GetPlayerBlackboard()` - returns an unsafe pointer to `Blackboard.Data` obtained by the current player.
- `long GetPlayerBlackboardContent(string in_name)` - returns a pointer to a class that inherits `app::player::BlackboardContent` obtained by the current player by name.
- `T* GetPlayerBlackboardContent<T>()` - returns an unsafe pointer to a `BlackboardContent` struct obtained by the current player.

Types;
- `struct Data` - a struct representation of `app::player::Blackboard`.
  - Members;
    - `MoveArray<Memory.Pointer<BlackboardContent>> BlackboardContents` - an array of pointers to `app::player::BlackboardContent` instances.
- `struct BlackboardContent` - a struct representation of `app::player::BlackboardContent`.