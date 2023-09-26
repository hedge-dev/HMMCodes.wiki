# Reflection

Provides methods for manipulating reflection data.

Functions;
- `T* GetDataPtr<T>(string in_rflName) where T : unmanaged` - returns a pointer to a struct pertaining to the reflection data.
- `ReflectionInfo<T> GetDataInfo<T>(string in_rflName) where T : unmanaged` - returns a `ReflectionInfo<T>` class containing the name, type and pointer to the reflection data.
- `object GetOriginalData(string in_rflName)` - returns the original struct by name for given reflection data (if it was backed up by `GetDataPtr<T>()`).
- `T GetOriginalData<T>(string in_rflName)` - same as above, but implicitly casted to the expected type.

Types;
- `class ReflectionInfo<T> where T : unmanaged` - a class containing basic information pertaining to reflection data.