The **`async`** modifier is used to construct asynchronous code.
By convention, asynchronous methods are named with "Async" to distinguish them.
The **`await`** keyword marks the variable containing the result.

```csharp
public int Addition()
{
  var a = SlowMethodOne();
  var b = SlowMethodTwo();
  return a + b;
}
```
```csharp
public async Task<int> AdditionAsync()
{
  var a = SlowMethodOneAsync();
  var b = SlowMethodTwoAsync();
  return await a + await b;
}
```
Return types used for async include:
- `Task`
- `Task<T>`
- `Void` should generally be avoided with the exception of event handlers

Async does not create new threads by default, so it is only suitable for UI and IO-bound methods, not 
CPU-bound methods.
