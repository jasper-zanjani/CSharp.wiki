**Delegates** are a functional programming feature in C# that facilitate loose coupling.
Delegates can be  used for messaging in .NET and especially to tie [ **events** ](Events) 
to event handlers, but they are no longer used as much as `Func<T,TResult>` and `Action<T>`.
A [ **delegate** ](Delegate) represents a contract between publisher of an event and 
its subscriber and determines the **signature** of the event handler method.

They take the form of a method signature using the `delegate keyword`, which functions as a blueprint
for the delegate, which is instantiated in the body of the code.
```cs
public delegate void WorkPerformedHandler(int hours, WorkType workType);
```
A function is coded which implements that signature.
```cs
static void WorkingHard(int n, WorkType w)
{
  Console.WriteLine($"Working hard at {w}, put in {n} hours in already! Whew")
}
```
Now the delegate is instantiated, using syntax similar to a class, passing in the name of the function.
```cs
static void Main(string[] args)
{
  WorkPerformedHandler del = new WorkedPerformedHandler(WorkingHard);
}
```

