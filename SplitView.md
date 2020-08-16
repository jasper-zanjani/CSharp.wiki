:point_right: [SplitView](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.controls.splitview?view=winrt-19041)
SplitView can be used to implement hamburger-style navigation.
SplitView has two attributes into which controls can be placed, `Pane` and `Content`. Pane is not displayed by default.
However, by setting the SplitView instance's `IsPaneOpen` attribute to True it can be displayed.

The `DisplayMode` attribute controls how the Pane interacts with Content with opened:
- **`Overlay`**: Pane covers up Content
- **`Inline`**: Pane pushes Content to the right.
- **`CompactInline`**: Where Pane will fit Pane elements closely, if `CompactPaneLength` is not specified
- **`CompactOverley`**: Pane's dimensions can be specified using `CompactPaneLength` and `OpenPaneLength`
