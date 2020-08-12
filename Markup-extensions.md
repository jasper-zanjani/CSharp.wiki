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


