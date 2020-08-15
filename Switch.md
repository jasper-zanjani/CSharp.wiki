:point_right: [`switch`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/switch)
```cs
switch (caseSwitch)
{
  case 1:
    Console.WriteLine("Case 1");
    break;
  case 2:
    Console.WriteLine("Case 2");
    break;
  default:
    Console.WriteLine("Everything else");
    break;
}
```
Switch can discriminate based on data type as well
```cs
  case Array arr:
    Console.WriteLine($"An array with {arr.Length} elements."};
    break;
```
