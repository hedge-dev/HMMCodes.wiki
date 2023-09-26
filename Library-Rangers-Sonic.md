# Sonic

Provides additional helpers specifically for `app::player::Sonic`.

Types;
- `enum StateID` - an enum containing all of Sonic's state IDs.

### Effect

Functions;
- `void SetCyloopAuraVisibility(bool in_isEnabled)` - determines whether the Cyloop aura should be rendered.

Types;
- `struct SonicEffectCyloop` - a struct representation of `app::player::SonicEffectCyloop`.
  - Members;
    - `PlayerEffect.Data PlayerEffect` - an instance of `app::player::PlayerEffect`, the base class for `app::player::SonicEffectCyloop`.
    - `bool IsLocalVisualModelUpdate` - determines if the visual model should update locally within `app::player::SonicEffectCyloop` or externally.