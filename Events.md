:point_right: [Events and routed events overview](https://docs.microsoft.com/en-us/windows/uwp/xaml-platform/events-and-routed-events-overview)

Events signal the occurrence of an action or notification. 
They are **raised** or **fired** (invoked) by the **publisher** and received by the **event handler** or **subscriber**. 
They represent a syntactic sugar over the [ **delegate** ](Delegate) structure, 
which is used as the pipeline to connect publisher and handler.

The simplest way to **define** an event, using the builtin EventHandler type, is as follows:
```cs
public event EventHandler Occurrence;
```

In actuality, EventHandler is itself a wrapper around a delegate, and any delegate can be wrapped
by the event:
```cs
public delegate void InformationNeeded(int n, string s);

class Form
{
  public event InformationNeeded FormEvent;
}
```

But because the event structure requires an object reference, the simplest implementation for **raising**
an event is more involved.
The event must be contained within a class that is instantiated and implemented in an event handler
that is a method within the same class.

The event is raised within that method after first checking if it is null (abbreviated syntax
using the [null-conditional member access operator](Operators) is equivalent.

The event handler is then raised within the class by another method, such as the constructor.
```cs
namespace SimpleEvent
{

  class Program
  {
    static void Main(string[] args)
    {
      TriggeringEvent eventTrigger = new TriggeringEvent();
    }

    public class TriggeringEvent
    {
      public event EventHandler Event;

      public TriggeringEvent()
      {
        OnEvent(this, EventArgs.Empty);
      }

      protected virtual void OnEvent(object s, EventArgs e)
      {
        var newEvent = Event as EventHandler;

        if (newEvent != null)
        {
          newEvent(this, EventArgs.Empty);
        }
        // Null-conditional operator available since C# 6:
        // newEvent?.Invoke(this, EventArgs.Empty);
      }
    }
  }
}
```

If the method signature of the event handler is made **public**, then the event can be raised externally
and called like any other method, and a slightly simpler example can be constructed.
```cs
namespace SimpleEvent
{
  class Program
  {
    static void Main(string[] args)
    {
      TriggeringEvent eventTrigger = new TriggeringEvent();
      eventTrigger.OnEvent(eventTrigger, EventArgs.Empty);
    }

    public class TriggeringEvent
    {
      public event EventHandler Event;

      public virtual void OnEvent(object s, EventArgs e)
      {
        Console.WriteLine("OnEvent");
        var newEvent = Event as EventHandler;
        newEvent?.Invoke(this, EventArgs.Empty);
      }
    }
  }
}
```
But conventionally, the event handler is not made public, but defined using the 
`protected virtual void` method signature.

The simplest is to add a subscriber to the event.
```cs
FormEvent += OnFormEvent;
```
This will execute the `OnFormEvent` method when FormEvent is triggered.

An event handler method can then instantiate the event:
```cs
protected virtual void OnFormHandler(int n, string s)
{
  if ( e != null )
  {
    e(n,s);
  }
}
```
And it is this event handler method that is called directly.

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
also exists which is a subtype of `delegate`. 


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



