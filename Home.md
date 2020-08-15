[Miles]: # "Miles, Robert. _C# Programming: The Yellow Book_."

# C#
TOLEARN:
- [ ] What are the files created in projects, like csproj, etc?
- [ ] What are the most common C# snippets supported by the VS Code plugin? (possibly [here](https://docs.microsoft.com/en-us/visualstudio/ide/visual-csharp-code-snippets?view=vs-2019))
  - [ ] How to add snippets in vim?
- [ ] What do some of the vocabulary used by C# mean? "accessor", "backing field"
- [ ] What is the syntax where an object is passed to a constructor?
```cs
var btn = new Button
{
  Margin = new Thickness(10, 20, 10, 30);
};
```
- [x] Where to learn more about C# concepts like **interface**?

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
    } 
  } 
}
```

#### Strings
Formatted strings
```c#
string word1 = "dreary";
string word2 = "weary";

Console.WriteLine($"Once upon a midnight {0}," word1);
Console.WriteLine($"While I pondered weak and {word2}");
```
#### Generics
**Generics** make it possible to define strongly-typed collections
```csharp
var list = new List<int>();
list.Add(1);
list.Add(2);
list.Add("three"); // error
```

### Tasks
#### 
