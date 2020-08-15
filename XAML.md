- :point_right: [XAML overview in WPF](https://docs.microsoft.com/en-us/dotnet/desktop-wpf/fundamentals/xaml)</li>
- :point_right: [XAML syntax guide](https://docs.microsoft.com/en-us/windows/uwp/xaml-platform/xaml-syntax-guide "XAML syntax guide")</li>

XAML is a declarative markup language used to create UIs for .NET Core apps.
The logic of the app is separated in **code-behind** files that are joined to the markup through partial class definitions.
In Visual Studio this is emphasized by the fact that the code-behind file is literally presented as a child node of the XAML document.

Every XAML **element** maps to a C# **class**, and every XAML **attribute** maps to a class **property** or an [ **event** ](Events).

There are several syntaxes available for use, that correspond to various methods of declaring objects:
<sup>[ref](https://docs.microsoft.com/en-us/windows/uwp/xaml-platform/xaml-syntax-guide "XAML syntax guide')</sup>
- [Object element syntax](#object-element-syntax)
- [Attribute syntax](#attribute-syntax)
- [Property element syntax](#property-element-syntax)
- [Content syntax](#content-syntax)
- Using a [ markup extension ](Markup-extension)

#### Object element syntax
To declare an object with object-element syntax, you write type's name within angle brackets, similar to HTML:
```xaml
<objectName></objectName>
```
When the object contains other objects, it is called a **container**.
If the object does not contain other objects, it can be declared with a self-closing tag:
```xaml
<StackPanel>
  <Button Content="Click Me"/>
</StackPanel>
```
#### Attribute syntax
#### Content syntax
**Content syntax**, also known as content property syntax, describes how direct content, that is, 
child elements added within an enclosing element, are assigned to a particular property of the 
containing element. 

This depends on the XAML processor finding the `ContentProperty` within the class 
associated with the containing element.
```csharp
[ContentProperty(Name="Content")] public class ContentControl { ... }
```

This is how direct content for elements like Button, TextBlock, and StackPanel can be assigned to
properties like Content, Text, and Children respectively.
#### Property element syntax
Complex properties use property element syntax to declare element properties using dot notation:
```xaml
<object.property>
</object.property>
```
In standard XML, such an element would be considered a separate element - one with a dot in its name - but in XAML the dot identifies the element as a property element.

The Visual Studio XAML parser will intelligently fill in **default properties**.
```xaml
<Button>
  <Button.Background>
    <SolidColorBrush Color="Blue"/>
  </Button.Background>
  <Button.Foreground>
    <SolidColorBrush Color="Red"/>
  </Button.Foreground>
  <Button.Content>
    This is a button
  </Button.Content>
</Button>
```
#### Type converters
**Type converters** can convert string representations of attribute values to property elements.
For example, a type converter is what is used with the XAML declaration `HorizontalAlignment="Left"`, which is mapped to a specific enumeration within the **Windows.UI.XAML** namespace.
<sup>[ref](https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/typeconverters-and-xaml "TypeConverters and XAML")</sup>
```xaml
<Button Margin="10,20,10,30" Content="Click me"/>
```
Equivalent to:
```xaml
<Button Content="Click me">
  <Button.Margin>
    <Thickness Left="10" Top="20" Right="10" Bottom="30"/>
  </Button.Margin>
</Button>
```
The root element (of which there must be only one in order to be a valid XAML file) contains attributes that define the XAML [ namespaces ](Namespaces) for the program that will be parsing the XAML file, or a [ **namescope** ](https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/wpf-xaml-namescopes).

The **`x:` prefix** is used to map the XAML namespace in various **programming constructs**:

#### StackPanel
StackPanels can have an `Orientation` attribute set to `Horizontal` or `Vertical`, which allows child elements to be arrayed intuitively.


#### Icons
Icons can be referenced by their `Symbol` name <sup>[ref](https://docs.microsoft.com/en-us/windows/uwp/design/style/segoe-ui-symbol-font#using-the-icons)</ref>
```xaml
<SymbolIcon Symbol="GlobalNavigationButton"/>
```
The icon can also be referenced as a `FontIcon`, either by specifying its typeface (Segoe MDL2 Assets) or by using the `SymbolThemeFontFamily` static resource.
```xaml
<FontIcon FontFamily="Segoe MDL2 Assets" Glyph="&#xE700;"/>
```
```xaml
<FontIcon FontFamily="{StaticResource SymbolThemeFontFamily}" Glyph="&#xE770;"/>
```

#### Multi-page navigation
Navigation between various XAML pages can be done by using `Frame.Navigate` within event handlers.

