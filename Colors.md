:point_right: [XAML theme resources](https://docs.microsoft.com/en-us/windows/uwp/design/controls-and-patterns/xaml-theme-resources "XAML theme resources")

Windows 10 themes ([ "Light" ](#light-theme), [ "Dark" ](#dark-theme), and "HighContrast" can be specified as a property of the 
Application element:

<sub>App.xaml</sub>
```xaml
RequestedTheme="Light"
```

Individual elements are colors by using [markup extension](Markup-extensions) [resource dictionaries](Resource-dictionaries):
```xaml
Background="{ThemeResource ApplicationPageBackgroundThemeBrush}"
```

Using the `ThemeResource` resource dictionary, you can use several colors tied to the accent color
chosen by the user in **Settings** > **Personalization** > **Colors**:
- `SystemControlHighlightAltListAccentHighBrush`
- `SystemControlHighlightAltListAccentMediumBrush`
- `SystemControlHighlightAltListAccentLowBrush`

#### Dark theme
![](img/dark-base.png)
![](img/dark-alt.png)
![](img/dark-chrome.png)
![](img/dark-list.png)

#### Light theme
![](img/light-base.png)
![](img/light-alt.png)
![](img/light-chrome.png)
![](img/light-list.png)
