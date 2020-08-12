:point_right: [XAML overview in WPF](https://docs.microsoft.com/en-us/dotnet/desktop-wpf/fundamentals/xaml)

XAML is a declarative markup language used to create UIs for .NET core apps.
The logic of the app is separated in **code-behind** files that are joined to the markup through partial class definitions.
In Visual Studio this is emphasized by the fact that the code-behind file is literally presented as a child node of the XAML document.

There are several syntaxes available for use.

Object elements are declared after an open angle bracket `<`, with properties expressed as attributes - this is called **attribute syntax**.
```xaml
<StackPanel>
  <Button Content="Click Me"/>
</StackPanel>
```
**Complex properties** cannot be expressed in this way, and a different syntax called **property element syntax** is used to describe them.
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
**Type converters** can convert string representations of attribute values to property elements.
For example, a type converter is what is used with the XAML declaration `HorizontalAlignment="Left"`, which is mapped to a specified enumeration within the **Windows.UI.XAML** namespace.
:point_right: [TypeConverters and XAML](https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/typeconverters-and-xaml)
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
The root element (of which there must be only one in order to be a valid XAML file) contains attributes that define the XAML namespaces for the program that will be parsing the XAML file, or a [ **namescope** ](https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/wpf-xaml-namescopes).
These schemas function as a contract, whereby both the consumer and producer of a XAML document agree on how it is to be implemented.
- `xmlns` indicates the default XAML namespace.
Any XML element that appears within a prefix is defined in this namespace.
Most WPF applications specify the namespace http://schemas.microsoft.com/winfx/2006/xaml/presentation, which defines UI elements.
But the schema itself is not available from that URL; it is merely a reference to a namespace that is interpreted by the XAML processor.
- `xmlns:x` indicates an additional namespace is to be accessed with the `x` prefix.
```xaml
<Page
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
</Page>
```
Within the typical XAML boilerplate code, the `mc` namescope is also defined.
```xaml
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
mc:Ignorable="d"
```
The **`x:` prefix** is used to map the XAML namespace in various **programming constructs**:
- `x:Key` sets a unique key for each resource in a **ResourceDictionary**
- `x:Class` specifies the CLR namespace and class name for the class that provides code-behind for a XAML page.

The [ `x:Class` ](https://docs.microsoft.com/en-us/dotnet/desktop-wpf/xaml-services/xclass-directive) directive configures XAML markup compilation to join partial classes between markup and code-behind.
In this example it can be seen how it refers to the `MainPage` class within the `Project` namespace.
```csharp
namespace Project
{
  public sealed partial class MainPage : Page
  {
    public MainPage()
    {
      this.InitializeComponent();
    }
  }
}
```
```xaml
<Page
  x:Class="Project.MainPage"
  ...>
...
</Page>
```

#### StackPanel
StackPanels can have an `Orientation` attribute set to `Horizontal` or `Vertical`, which allows child elements to be arrayed intuitively.

#### RelativePanel
Supports several attached properties that allow elements to be aligned with siblings or with the panel itself.
These 
- **Panel alignment relations** like `AlignLeftWithPanel`, `AlignTopWithPanel`, `AlignRightWithPanel`, `AlignBottomWithPanel`,  align controls to the border of the RelativePanel containing them.
- **Sibling alignment relationships** like `AlignLeftWith`, `AlignTopWith`, `AlignVerticalCenterWith` etc. specify the name of a sibling control to provide alignment.
- **Sibling positional relations** like `LeftOf`, `Above`, `RightOf`, and `Below` also specify a sibling control.

#### SplitView
SplitView can be used to implement hamburger-style navigation.
SplitView has two attributes into which controls can be placed, `Pane` and `Content`. Pane is not displayed by default.
However, by setting the SplitView instance's `IsPaneOpen` attribute to True it can be displayed.

The `DisplayMode` attribute controls how the Pane interacts with Content with opened:
- **`Overlay`**: Pane covers up Content
- **`Inline`**: Pane pushes Content to the right.
- **`CompactInline`**: Where Pane will fit Pane elements closely, if `CompactPaneLength` is not specified
- **`CompactOverley`**: Pane's dimensions can be specified using `CompactPaneLength` and `OpenPaneLength`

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
Navigatin between various XAML pages can be done by using `Frame.Navigate` within event handlers.

### Input controls
#### CheckBox

