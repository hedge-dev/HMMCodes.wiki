# Table of contents
- [Static reference](#static-reference)

# Static reference
To reference a library, you can use the `#lib` preprocessor directive.

### Examples

```csharp
Library "ExampleLibrary" by "Hyper"
{
    public void MyFunction()
    {
        Console.WriteLine("Hello world!");
    }
}

Code "Example Code" by "Hyper"
//
    #lib "ExampleLibrary"
//
{
    ExampleLibrary.MyFunction();
}
```

***

You can also avoid constantly writing the library's class name with the `using` directive.

### Examples

```
Code "Example Code" by "Hyper"
//
    #lib "ExampleLibrary"

    using static ExampleLibrary;
//
{
    MyFunction();
}
```

***

Although, this is only recommended for libraries that won't have conflicting members, as two libraries containing members with identical names may conflict. To work around this, you can create aliases instead.

### Examples

```
Code "Example Code" by "Hyper"
//
    #lib "ExampleLibrary"

    using EL = ExampleLibrary;
//
{
    EL.MyFunction();
}
```