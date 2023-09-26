# Table of contents
- [Setting up a development environment](#setting-up-a-development-environment)
- [Writing codes](#writing-codes)
  - [Examples](#examples)
  - [Optional attributes](#optional-attributes)
- [Memory](#memory)
  - [Reading](#reading)
    - [Examples](#examples-1)
  - [Writing](#writing)
    - [Examples](#examples-2)
- [Assembly injection](#assembly-injection)
  - [Examples](#examples-3)
- [Signature scanning](#signature-scanning)
  - [Examples](#examples-4)

# Setting up a development environment
Hedge Mod Manager supports two methods of storing codes;
- Creating a work folder in your mods directory at `./.hedgemm/work/Codes/` (recommended).
- Creating a file in your mods directory called `ExtraCodes.hmm`.

If you're using the work folder, you should create a file for each code you want to write with a `*.hmm` file extension.

**Do not write new codes in `Codes.hmm`**, any new additions to this file will be erased when your codes are updated within Hedge Mod Manager.

No IDE is required to write HMM codes, but it is highly recommended you use [Visual Studio Code](https://code.visualstudio.com/), as it can provide syntax highlighting.

# Writing codes
Codes start with an identifier to determine how they should behave when executed by the mod loader.

The identifiers are the following;
- `Code` - execute this code every frame.
- `Patch` - execute this code only once before any game code is executed.

The identifier must be followed by a string literal for the code name.

Your code should be written in C#, within the limitations of .NET Standard 2.0.

## Examples
```
Code "Example Code"
// Write your code here.

Patch "Example Patch"
// Write your code here.
```

## Optional attributes
- `by` - used by Hedge Mod Manager to display the author of the code.
  <h4>Example</h4>
  
  ```
  Code "Example Code" by "Sajid"
  ```

- `in` - used by Hedge Mod Manager to display the category of the code.
  <h4>Example</h4>
  
  ```
  Code "Example Code" in "General" by "Hyper"
  ```

- `does` - used by Hedge Mod Manager to display the description of the code.
  <h4>Single Line Example</h4>
  
  ```
  Code "Example Code" in "General" by "Hyper" does "A code to show examples with."
  ```
  <h4>Multiple Line Example</h4>
  
  ```
  Code "Example Code" in "General" by "Hyper" does
  /*
  A code to show examples with, but also with multiple lines.

  Anything past the first line will be displayed fully in the
  about window when double-clicking a code.

  You can also resize the description box in the UI to fit the
  whole description, or double-click the splitter to resize it
  automatically to fit all the text.
  */
  ```

# Memory

## Reading
The following functions are exposed for reading from a memory address;

```csharp
char[] Read(IntPtr address, IntPtr count);

T Read<T>(long address) where T : unmanaged
T Read<T>(IntPtr address) where T : unmanaged
```

### Examples

```csharp
// Read a float value from the specified memory location and output it to the console.
Console.WriteLine(Read<float>(myLocation));
```

## Writing
The following functions are exposed for writing to a memory address;

```csharp
void Write<T>(long address, T data) where T : unmanaged
void Write<T>(long address, params T[] data) where T : unmanaged

// Use WriteProtected for writing data to protected memory pages.
void WriteProtected<T>(long address, T data) where T : unmanaged
void WriteProtected<T>(long address, params T[] data) where T : unmanaged
```

### Examples

```csharp
// Write a 64-bit integer with the value of 1337 at the specified memory location.
Write<long>(myLocation, 1337); // Implicit
Write(myLocation, 1337L);      // Explicit

// Write a byte with the value of 5 at the specified memory location.
Write<byte>(myLocation, 5); // Implicit
Write(myLocation, (byte)5); // Explicit

// Write an array of bytes at the specified memory location.
Write<byte>(myLocation, new byte[] { 1, 3, 3, 7 }); // Implicit
Write(myLocation, new byte[] { 1, 3, 3, 7 });       // Explicit
```

# Assembly injection
Codes have functions for assembling x86-64 code at runtime and injecting it.

The following functions are used for hooking assembly code;

```csharp
// instructions:         The instructions to assemble.
// address:              The address to insert the hook at.
// behavior (optional):  The behavior of the hooked code (see HookBehavior enum below).
// parameter (optional): The execution mode of the hooked code (see HookParameter enum below).
void WriteAsmHook(string instructions, long address, HookBehavior behavior, HookParameter parameter);
void WriteAsmHook(long address, HookBehavior behavior, params string[] instructions);

// HookBehavior.Before:  Write a jump/call to the custom code before the original code is done.
// HookBehavior.After:   Write a jump/call to the custom code after the original code is done (default).
// HookBehavior.Replace: Write a jump/call over the original code, replacing it entirely (recommended if the original code contains jumps and calls).
public enum HookBehavior
{
    Before, After, Replace
}

// HookParameter.Jump: Jump to the custom code (default).
// HookParameter.Call: Call the custom code as its own function.
public enum HookParameter
{
    Jump, Call
}
```

A hook will replace an instruction at the starting address with a `jmp`/`call` instruction (depending on `HookParameter`) to the custom code in memory. Please be wary of the length of this instruction when using hooks to ensure the original code will still be valid once jumped back into.

- 32-bit `jmp` is 5 bytes.
- 64-bit `jmp` is 14 bytes.

## Examples

```csharp
// Writes a mid-asm hook at the specified address that replaces the original code.
WriteAsmHook
(
    @"
        mov eax, eax
        xor eax, eax
    ",

    myHookLocation,

    HookBehavior.Replace
);

// Writes a mid-asm hook at the specified address that executes after the original code.
WriteAsmHook(myHookLocation, HookBehavior.After, "mov eax, eax", "xor eax, eax");
```

# Signature scanning
Codes have support for scanning memory for code-style patterns (added in v1.2).

The following functions are available;

```csharp
// Pattern length must be equal to mask length.
IntPtr ScanSignature(byte[] pattern, string mask);
long ScanSignature(string pattern, string mask);
```

## Examples
```csharp
// Write a NOP instruction where the pattern matches.
WriteNop(ScanSignature("\xAA\xBB\xCC\x00\xDD\xEE", "xxx?xx"), 1);
```