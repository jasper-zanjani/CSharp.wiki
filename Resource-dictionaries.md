:point_right: [`ResourceDictionary`](https://docs.microsoft.com/en-us/uwp/api/Windows.UI.Xaml.ResourceDictionary?view=winrt-19041)

```xaml
<!-- ResourceDictionaries/ButtonDictionary.xaml -->
<ResourceDictionary>
  <Style TargetType="Button" x:Key="SubmitButton">
    <Setter Property="Background" Value="Green"/>
    <Setter Property="Padding" Value="5"/>
  </Style>
</ResourceDictionary>
```
```xaml
<!-- App.xaml -->
<Application>
  <Application.Resources>
    <ResourceDictionary Source="ResourceDictionaries/ButtonDictionary.xaml"/>
  </Application.Resources>
```
Buttons will now be able to be styled using a [ markup extension ](Markup-extensions)
```xaml
<Button Style="{StaticResource SubmitButton}" Content="Submit"/>
```
<sup>[YouTube](https://www.youtube.com/watch?v=Y9hElE-vx34 "XAML WPF - Styles Part 3, Resource Dictionaries")</sup>

#### Merged dictionaries
Managing a consistent style will typically necessitate using multiple resource dictionaries.
But some elements can only contain a single ResourceDictionary element.

The solution is to place a `ResourceDictionary.MergedDictionaries` property element within the outermost `ResourceDictionary`.
Multiple `ResourceDictionary` objects can be placed as children of it.

```xaml
<Page.Resources>
  <ResourceDictionary>
    <ResourceDictionary.MergedDictionaries>
      <ResourceDictionary Source="Dictionary1.xaml" />
      <ResourceDictionary Source="Dictionary2.xaml" />
  </ResourceDictionary>
</Page.Resources>
```
