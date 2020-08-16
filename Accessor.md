:point_right: [Using Properties](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/using-properties)

An object property appears to be a field, but it is implemented as a **get** accessor and a **set** accessor.
These accessors can validate data, trigger and handle events, and change the values of other fields.
```cs
public class Date
{
  private int _month = 7;  // Backing store

  public int Month
  {
    get => _month;
    set
    {
      if ((value > 0) && (value < 13))
      {
        _month = value;
      }
    }
  }
}
```
The real location of a property's data is called the property's **backing store**, conventionally private.

The set accessor uses an implicit parameter called `value`, whose value is the type of the property.
```cs
class Person
{
  private string _name;  // the name field
  public string Name    // the Name property
  {
    get => _name;
    set => _name = value;
  }
}
```
