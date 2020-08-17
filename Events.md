:point_right: [Events and routed events overview](https://docs.microsoft.com/en-us/windows/uwp/xaml-platform/events-and-routed-events-overview)

Events signal the occurrence of an action or notification. 
They are **raised** or **fired** by the **publisher** and received by the **subscriber**, 
or **event handler**.  
They represent an abstraction of the [ **delegate** ](Delegate)

**Event firing** refers to the invocation of a named event handler.

But **event wiring** refers to the process of adding subscribers to an event.
In implementation, this involves adding the subscribers to the invocation list of the 
delegate that is used to tie the event to event handler.

By convention, the method signature for every event handler includes two parameters:
- **`object sender`**  a reference to the object to which the handler is attached
- **`e`** event data of any of various `EventArgs` types
(i.e. RoutedEventArgs, SelectionChangedEventArgs, TextChangedEventArgs, DependencyPropertyChangedEventArgs, etc.)

`Delegate` forms the base type of the new `event` type. But an `EventHandler` type 
also exists which is a subtype of `delegate`
```cs
public delegate void WorkPerformedHandler(int hours, WorkType workType);
public event WorkPerformedHandler WorkPerformed;
```

#### Example
A delegate is defined, which determines the signature of the event handler: <sup>[ref](https://www.youtube.com/watch?v=jQgwEsJISy0)</sup>
```cs
public delegate void VideoEncodedEventHandler(object sender, EventArgs e);
```
An event is defined which is based on the delegate:
```cs
public event VideoEncodedEventHandler VideoEncoded;
```
By convention, event publishers should be `protected virtual void` and should begin with "On":
```cs
protected virtual void OnVideoEncoded()
{
  if (VideoEncoded != null) VideoEncoded(this, EventArgs.Empty)
}
```
Here, the event is raised within code:
```cs
namespace EventsAndDelegates
{
  public class VideoEncoder
  {

    public void Encode (Video video)
    {
      Console.WriteLine("Encoding video...");
      Thread.Sleep(3000);
      OnVideoEncoded();
    }
  }
}
```
In XAML, event handlers are specified by the method name:
```xaml
<Button x:Name="showUpdatesButton" Click="ShowUpdatesButton_Click"/>
```

#### Events
- [Page](Page)
  - [Loaded](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.frameworkelement.loaded?view=winrt-19041)
  - [Unloaded](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.frameworkelement.unloaded?view=winrt-19041)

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


