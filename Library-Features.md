# Table of contents
- [Attributes](#attributes)
  - [Initializer](#initializer)
    - [Examples](#examples)
  - [Update](#update)
    - [Examples](#examples-1)

# Attributes
## Initializer
Using the `LibraryInitializer` attribute, you can mark a public function to be executed when your library is referenced.

### Examples

```csharp
Library "ExampleLibrary" by "Hyper"
{
    [LibraryInitializer]
    public void Init()
    {
        Console.WriteLine("Library initialised!");
    }
}
```

## Update
Using the `LibraryUpdate` attribute, you can mark a public function to be executed every frame.

### Examples

```csharp
Library "ExampleLibrary" by "Hyper"
{
    [LibraryUpdate]
    public void Update()
    {
        Console.WriteLine("Library updated!");
    }
}
```