# States

Provides structs for many `app::player::PlayerStateActionBase` types.

Types;
- `struct StateDoubleJump` - a struct representation of `app::player::StateDoubleJump`.
  - Members;
    - `float DropDashChargeTimer` - the amount of time the Drop Dash has been charged for.
***
- `struct StateRecoveryJump` - a struct representation of `app::player::StateRecoveryJump`.
  - Members;
    - `bool IsDropDashCharge` - determines whether the player is charging a Drop Dash.