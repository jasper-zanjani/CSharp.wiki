Interfaces describe a group of related functions that can belong to any class or struct.
They contain only abstract methods and properties, but no fields,  and are used in C# because
the language does not support multiple inheritance.  Interfaces are conventionally named beginning 
with the capital `I`.
```csharp
interface IAnimal
{
  void IanimalSound();
  void run();
}
```
The interface is "implemented" by a class using the `:` symbol.
Note the `override` keyword is not used.
```csharp
class Pig : IAnimal
{
  public void animalSound()
  {
    Console.WriteLine("Oink");
  }
}
```
Now an instantiated object can use that method, but `IAnimal` itself cannot be used to instantiate
an object directly.
```csharp
class Program
{
  static void Main(string[] args)
  {
    Pig myPig = new Pig();
    myPig.animalSound();
  }
}
```

