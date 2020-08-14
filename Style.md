C# **brace styling** is contested, although by default braces are on their own line:
```csharp
class Thing
{
  void foo()
  {
    if (a)
    {
      bar();
    }
    else
    {
      baz();
    }
  }
}
```
**Java style** is much more compact, but less common:
```csharp
class Thing {
  void foo() {
    if (a) {
      bar();
    } else {
      baz();
    }
  }
}
``
