:point_right: [Events and routed events overview](https://docs.microsoft.com/en-us/windows/uwp/xaml-platform/events-and-routed-events-overview)

Events signal the occurrence of an action or notification. 
They are **raised** or **fired** (invoked) by the **publisher** and received by the **event handler** or **subscriber**. 
They represent a syntactic sugar over the [ **delegate** ](Delegate) structure, 
which is used as the pipeline to connect publisher and handler.

While a delegate can be defined within a namespace, an event object itself cannot be defined
directly inside a namespace, but must belong to a class.
```cs
namespace Project
{
  // This produces compiler error CS0116

  public event EventHandler EventDetected;
}
```

**Event wiring** refers to the process of adding subscribers to an event.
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
#### Event firing
1. Code body **raises event** by **calling event publisher**.
2. Publisher calls event, passing sender object and `EventArgs`
3. Event definition itself uses the handler as data type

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
### Examples
#### Starships
In [ this example ](https://github.com/jasper-zanjani/CSharp/commit/ff3fde8e44b9aa80f5a6efd459bcf5d68d2d02df)
, adapted from a Pluralsight course, the `OnMissionAccomplished` and `OnMissionStatusReport` 
event handlers send two different types of events, respectively: `MissionStatusReport` 
and `MissionAccomplished`. Even though both of these events are `EventHandler` types,
they are actually events.



