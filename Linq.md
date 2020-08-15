**Language Integrated Query (LINQ)** refers to technologies used in C# to facilitate querying of
collections. These are implemented as collection methods (in the **System.Linq** assembly) that can
be chained in what is called **LINQ method syntax**. 
function passed as argument to the LINQ method.
```cs
var filteredCountries = countries.Where(x => !x.Name.Contains(',');
```
An alternative syntax that resembles SQL is called **query syntax**:
```cs
var filteredCountries = from country in countries where !country.Name.Contains(',') select country;
```
Every individual element in the (enumerable) collection is evaluated in the [lambda](Delegate).
Notably, unlike loop structures in C#, LINQ methods can work on unordered collections like Dictionaries.

:point_right: [LINQ methods](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/ef/language-reference/supported-and-unsupported-linq-methods-linq-to-entities)

Methods include:
- [`OrderBy`](https://docs.microsoft.com/en-us/dotnet/api/system.linq.queryable.orderby)
- [`OrderByDescending`](https://docs.microsoft.com/en-us/dotnet/api/system.linq.queryable.orderbydescending)
- `Take` (cf. SQL `OUTPUT`)
- `Where`
