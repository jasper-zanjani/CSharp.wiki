:point_right: [Events and routed events overview](https://docs.microsoft.com/en-us/windows/uwp/xaml-platform/events-and-routed-events-overview)

**Event wiring** signifies that occurrences of an event should invoke a named handler method.
Event handlers are specified by the method name
```xaml
<Button x:Name="showUpdatesButton"
  Click="ShowUpdatesButton_Click"/>
```
The method signature for every event handler includes two parameters:
- **`sender`** of type `Object`, a reference to the object to which the handler is attached
- **`e`** event data of various types, typically ending in "Event Args" 
(i.e. RoutedEventArgs, SelectionChangedEventArgs, TextChangedEventArgs, DependencyPropertyChangedEventArgs, etc.)

#### PropertyChangedEventHandler
This event handler is implemented by the INotifyPropertyChanged interface, which is used
to publish notifications when properties have changed.
```cs
using System.ComponentModel;

namespace WiredBrainCoffee.CustomersApp.Model
{
  public class Customer : INotifyPropertyChanged
  {
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public bool IsDeveloper { get; set; }

    public event **PropertyChangedEventHandler** PropertyChanged;

    private void OnPropertyChanged(string propertyName)
    {
      PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
  }

}
```

#### Events
- [Page](Page)
  - [Loaded](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.frameworkelement.loaded?view=winrt-19041)
  - [Unloaded](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.frameworkelement.unloaded?view=winrt-19041)
