The **Page** element in [UWP](UWP) is equivalent to [Window](Window) in [WPF](WPF).

Page elements can only contain a `Content` sub-element, and do not accept `Children`.
This means that when using `StackPanel`s, a single `StackPanel` must be created as child to `Page` that will server as a container for the rest of the content.
In this sense, `StackPanel`s function similarly to HTML `div` tags.

#### Events
Handlers for Loaded and Unloaded are automatically attached to any page that uses the `NavigationHelper` class.
- [Loaded](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.frameworkelement.loaded?view=winrt-19041)
- [Unloaded](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.frameworkelement.unloaded?view=winrt-19041)
