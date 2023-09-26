# MathHelpers

Provides utilities for various math-related functions.

Functions;
- `T Clamp<T>(T in_value, T in_minValue, T in_maxValue) where T : IComparable<T>` - clamps the input value between the min and max values (provided because .NET Standard 2.0 does not have `Math.Clamp()`.
- `T FloatPercentToRange<T>(float in_value)` - interpolates a float value between 0.0f and 1.0f to the implicit data type.
- `float Lerp(float in_start, float in_end, float in_time)` - performs linear interpolation between the start and end value with the specified time.