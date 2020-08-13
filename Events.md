:point_right: [Events and routed events overview](https://docs.microsoft.com/en-us/windows/uwp/xaml-platform/events-and-routed-events-overview)

**Event wiring** signifies that occurrences of an event should invoke a named handler method.
Event handlers are specified by the method name
```xaml
<Button x:Name="showUpdatesButton"
  Click="ShowUpdatesButton_Click"/>
```
Two values are available as input for each handler invocation
- **Sender**, a reference to the object where the handler is attached
- Event data of the `RoutedEventArgs` type, generally appearing as `e`

#### Events
- [Page](Page)
  - [Loaded](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.frameworkelement.loaded?view=winrt-19041)
  - [Unloaded](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.frameworkelement.unloaded?view=winrt-19041)
