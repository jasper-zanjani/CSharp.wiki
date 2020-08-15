:point_right: [XAML theme resources](https://docs.microsoft.com/en-us/windows/uwp/design/controls-and-patterns/xaml-theme-resources "XAML theme resources")

Windows 10 themes ([ "Light" ](#light-theme), [ "Dark" ](#dark-theme), and "HighContrast" can be specified in the root property of the 
Application element:
```xaml
RequestedTheme="Light"
```
<sup>App.xaml</sup>

Individual elements are colors by using [markup extension](Markup-extensions) [resource dictionaries](Resource-dictionaries):
```xaml
Background="{ThemeResource ApplicationPageBackgroundThemeBrush}"
```

Using the `ThemeResource` resource dictionary, you can use several colors tied to the value set by the user in **Settings** > **Personalization** > **Colors**
- `SystemControlHighlightAltListAccentHighBrush`
- `SystemControlHighlightAltListAccentMediumBrush`
- `SystemControlHighlightAltListAccentLowBrush`

#### Dark theme
Base&#10;Chrome | Alt&#10;List
:--- | :---
![](img/dark-base.png) | ![](img/dark-alt.png)
![](img/dark-chrome.png) | ![](img/dark-list.png)

#### Light theme
Base&#10;Chrome | Alt&#10;List
:--- | :---
![](img/light-base.png) | ![](img/light-alt.png)
![](img/light-chrome.png) | ![](img/light-list.png)
