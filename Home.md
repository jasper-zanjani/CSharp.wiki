[Miles]: # "Miles, Robert. _C# Programming: The Yellow Book_."

# C#
TOLEARN:
- What are the files created in projects, like csproj, etc?
- What are the most common C# snippets supported by the VS Code plugin? (possibly [here](https://docs.microsoft.com/en-us/visualstudio/ide/visual-csharp-code-snippets?view=vs-2019))
  - How to add snippets in vim?
- What do some of the vocabulary used by C# mean? "accessor", "backing field"
- Where to learn more about C# concepts like **interface**?


Hello World program illustrating the basic structural template
```c#
using System;

namespace HelloWorld {
  class Program {
    public static void Main() {
      Console.WriteLine('Hello World!'); 
} } }
```
Abstracting a function and calling it <sup>[Miles][Miles]</sup>
```c#
using System;

namespace HelloWorld {
  class Program {
    static void doit () {
      Console.WriteLine ("Hello"); 
    }
    public static void Main () {
      doit();
      doit(); 
} } }
```

Formatted strings
```c#
string word1 = "dreary";
string word2 = "weary";

Console.WriteLine($"Once upon a midnight {0}," word1);
Console.WriteLine($"While I pondered weak and {word2}");
```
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
A more fully-featured way of setting class properties uses the `propfull` snippet
```c#
private int myVar;
public int MyProperty {
  get { return myVar; }
  set { myVar = value; }
}
```
Setting UI elements in XAML can be much less verbose than equivalent C#.
