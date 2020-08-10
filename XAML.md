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
**Markup extensions** are placed between curly braces `{` and `}` and create a reference to a [ **ResourceDictionary** ](https://docs.microsoft.com/en-us/uwp/api/Windows.UI.Xaml.ResourceDictionary?view=winrt-19041).
The most common markup extensions are:
- `Binding` for data binding expressions
- `StaticResource` and `DynamicResource`
- `ThemeResource` for UWP
```xaml
<Page
  ...
  Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
```
In this example, `StaticResource` returns a reference to a style that was previously instantiated as a keyed resource in a resource dictionary.
```xaml
<Page.Resources>
  <SolidColorBrush x:Key="MyBrush" Color="Gold"/>
  <Style TargetType="Border" x:Key="PageBackground">
    <Setter Property="Background" Value="Blue"/>
  </Style>

</Page.Resources>
<StackPanel>
  <Border Style="{StaticResource PageBackground}">

  </Border>
</StackPanel>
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
