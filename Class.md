Object-oriented programming <sup>[ref](https://channel9.msdn.com/Series/CSharp-Fundamentals-for-Absolute-Beginners/Understanding-Classes)</sup>
```c#
namespace SimpleClasses {
  class Program {
    static void Main(string[] args) {
      Car myCar = new Car();
      myCar.Make = "Oldsmobile";
      myCar.Model = "Cutlass Supreme";
      myCar.Year = 1986;
      myCar.Color = "Silver";
      Console.WriteLine("{0} {1} {2} {3}", myCar.Make, myCar.Model, myCar.Year, myCar.Color);
    }
  class Car {
    public string Make { get; set; }
    public string Model { get; set; }
    public int Year { get; set; }
    public string Color { get; set; }
  }
}
```
There is a shorthand method to declare **automatic properties** (using the snippet "prop"):
```csharp
string Name { get; set; }
```
The full implementation, using a private **backing variable** (and reproduced by the snippet "fullprop"):
```csharp
private string _name:
public string Name
{
  get { return _name; }
  set { _name = value; }
}
```
#### Constructor
C# **constructors** are methods with the same name as the enclosing class. Be mindful **not** to specify
a return data type, not even `void`

Cause | Effect
:--- | :---
<div class="highlight highlight-source-cs"><pre><span class="pl-k">class</span> <span class="pl-en">BaseClass</span>&#10;{&#10;  <span class="pl-k"private void</span> <span class="pl-en">BaseClass</span> { }&#10;}</pre></div> | :thumbsdown:
<pre>class BaseClass&#10;{&#10;  private BaseClass { }&#10;}</pre> | :thumbsup:

```cs
class BaseClass
{
  private void BaseClass // :thumbsdown:
  {
  }
}
```
```cs
class BaseClass
{
  private BaseClass // :thumbsup:
  {
  }
}
```
#### Inheritance
Classes can only inherit from a single parent class - the parent class is indicated after the `:`
symbol (see [interfaces](Interface)).
```csharp
public partial class Dog
{
  private void Foo() { }
  internal void Bar() { }
}
class Poodle : Dog { }
```
Classes can be declared with various keywords that affect the compiler's behavior.
These are intended to prevent what would be runtime errors by turning them into compile-time errors,
improving code quality.
- `static` prevents instantiation
- `abstract` indicates the class is to be completed in a derived class. Every method marked as
abstract has to be implemented in the derived class, and the class has to be marked with 
`abstract` as well.
- `sealed` prevents inheritance
- `partial` allows the same class to be defined across multiple files

#### Base
The `base` keyword is used to access members of the base class from within a derived class. It is
permitted only in a constructor, an instance method, or an instance property **accessor**. It is
an error to use the base keyword from within a static method.

:point_right: [`base`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/base)

```cs
public class BaseClass
{
  public BaseClass() { }
}

public class DerivedClass : BaseClass
{
  public DerivedClass() : base()
}
```


#### Struct
`struct` is a **value type** used to represent a single value, and is considered less extensible
than `class`. 

#### Methods
The **method signature** consists of the method name and the type and kind of each of its formal
parameters, not including the return type. Conventionally, method names in C# are camel-case. 
**Overloading** a method is possible by defining a second method with the same name but a different
number of parameters.
```
public void SetName(string name)
{
}
public void SetName(sring name, int number)
{
}
```
