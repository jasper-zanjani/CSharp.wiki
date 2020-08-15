C# arrays are strongly-typed, and declared in a distinct way. All elements are of the declared type, 
but the type takes a `[]` square brackets suffix to indicate the item is an array. The number of 
elements is specified as an argument to the constructor, but it is provided between another pair of 
`[]` square brackets.
```csharp
Musician[] musicians = new Musician[2];
musicians[0] = new Musician{Name="Robert", Instrument="Guitar"}
musicians[1] = new Musician{Name="Sarah", Instrument="Keyboard"}
```

C# **List**s are also strongly-typed but declared using the [Generic](Generic) structure 
(System.Collections.Generic).
```csharp
List<Musician> musicians = new List<Musician>();
musicians.Add( new Musician({Name="Robert", Instrument="Guitar"} );
musicians.Add( new Musician({Name="Sarah", Instrument="Keyboard"} );
```
