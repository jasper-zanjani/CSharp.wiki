By default, XAML attribute values are strings. In order for the XAML processor to interpret them
as objects, they must be converted.

**Type converters** can convert string representations of attribute values to property elements.
For example, a type converter is what is used with the XAML declaration `HorizontalAlignment="Left"`, 
which is mapped to a specific enumeration within the **Windows.UI.XAML** namespace.
<sup>[ref](https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/typeconverters-and-xaml "TypeConverters and XAML")</sup>

In UWP, the XAML processor integrates the conversion logic to 
convert the Margin declaration to a `Thickness` object. But in [ WPF ](WPF), TypeConverters are used.
```xaml
<Button Margin="10,20,10,30" Content="Click me"/>
```
```cs
var btn = new Button
{
  Margin = new Thickness(10, 20, 10, 30);
};
```
