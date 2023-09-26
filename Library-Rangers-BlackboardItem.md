# BlackboardItem

Provides access to `app::player::BlackboardItem` from Sonic Frontiers.

Functions;
- `Data* Get()` - returns an unsafe pointer to an instance of `BlackboardItem.Data`.

Types;
- `struct Data` - a struct representation of `app::player::BlackboardBattle`.
  - Members;
    - `Blackboard.BlackboardContent BlackboardContent` - an instance of `app::player::BlackboardContent`, the base class for `app::player::BlackboardItem`.
    - `int RingCapacity` - the maximum amount of rings the player can hold.
    - `int RingCount` - the current ring count for the player.