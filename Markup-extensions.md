**Markup extensions** are placed between curly braces `{` and `}` and create a reference to a 
[ **ResourceDictionary** ](Resource-dictionaries).  They can be used to unify styling across an 
application.

The most common markup extensions are:
- `StaticResource` refers to resources defined in [ resource dictionaries ](Resource-dictionaries)
- `ThemeResource` for Windows native themeing :point_right: [Colors](Colors)
- `Binding` for data binding expressions, which require the bound property to be a [dependency property](Dependency-property)

Here, the background of the grid is bound to a color from the Windows-native theming
and the TextBlock's Foreground property is bound to a color defined in a resource dictionary
defined on the same page.
```xaml
<Page>
  <Page.Resources>
    <SolidColorBrush x:Key="MyBrush" Color="Brown" />
  </Page.Resources>

  <Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
    <TextBlock Text="Hello World" Foreground="{StaticResource MyBrush}" />
  </Grid>
</Page>
```
<sup>[Channel 9](https://channel9.msdn.com/Series/Windows-10-development-for-absolute-beginners/UWP-028-XAML-Styles "UWP course - XAML Styles")

Multiple properties can be set at the same time by setting a `Style` property element.
```xaml

<Page>
  <Page.Resources>
    <Style TargetType="Button" x:Key="MyButtonStyle">
      <Setter Property="Background" Value="Blue"/>
      <Setter Property="FontFamily" Value="Arial Black"/>
      <Setter Property="FontSize" Value="36"/>
    </Style>
  </Page.Resources>

  <Button Content="Hello world" Style="{StaticResource MyButtonStyle}"/>
</Page>
```
