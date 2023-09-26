# BlackboardStatus

Provides access to `app::player::BlackboardStatus` from Sonic Frontiers.

Functions;
- `Data* Get()` - returns an unsafe pointer to an instance of `BlackboardStatus.Data`.
- `bool IsSuper()` - returns whether the current player is in their Super form.

Macros;
- `IS_STATE_FLAG(in_name)` - returns whether the input state flag is active.
- `IS_WORLD_FLAG(in_name)` - returns whether the input world flag is active.

Types;
- `struct Data` - a struct representation of `app::player::BlackboardStatus`.
  - Members;
    - `Blackboard.BlackboardContent BlackboardContent` - an instance of `app::player::BlackboardContent`, the base class for `app::player::BlackboardStatus`.
    - `bool IsSuper` - determines if the current player is in their Super form.
    - `long StateFlags` - bitflags representing state statuses.
    - `long WorldFlags` - bitflags representing world statuses.
- `enum StateFlags` - an enum containing known state flags.
- `enum WorldFlags` - an enum containing known world flags.