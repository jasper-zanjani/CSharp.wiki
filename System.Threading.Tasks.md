## Task.Parallel
#### Parallel.Invoke
`Invoke()` method accepts `Action` delegates and creates a `Task` for each of them.
```csharp
static void Task1() {
  Thread.Sleep(1000);
}
static void Task2() {
  Thread.Sleep(2000);
}
static void Main(string[] args) {
  Parallel.Invoke(() => Task1(), () => Task2());
  Console.WriteLine("Finished processing.")
  Console.ReadKey();
}
```
#### Parallel.ForEach
#### Parallel.For
