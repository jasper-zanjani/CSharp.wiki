:point_right: [Events and routed events overview](https://docs.microsoft.com/en-us/windows/uwp/xaml-platform/events-and-routed-events-overview)

Events signal the occurrence of an action or notification. 
They are **raised** or **fired** (invoked) by the **publisher** and received by the **event handler** or **subscriber**. 
They represent a syntactic sugar over the [ **delegate** ](Delegate) structure, 
which is used in the background as the pipeline to connect publisher and handler.

The simplest way to **define** an event, using the builtin EventHandler type, is as follows:
```cs
public event EventHandler Occurrence;
```

In actuality, EventHandler is itself a wrapper around a delegate, and any delegate can be wrapped
by the event by the delegate's name as the event's data type:
```cs
public delegate void InformationNeeded(int n, string s);

class Form
{
  public event InformationNeeded FormEvent;
}
```

But because the event structure requires an object reference, the simplest implementation for **raising**
an event is more involved. This is because the **Main** entry-point for C# programs is static, 
and not an object instance.

The event must be defined within a class that is then instantiated.
The event is implemented in an event handler that is a method within the same class that defines the
event. After first checking if the event is null (abbreviated syntax
using the [null-conditional member access operator](Operators) is equivalent) the event object is called.

Here, the event handler is called by the constructor itself.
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
Conventionally, however, the event handler is not made public, but defined using the 
`protected virtual void` method signature.

**Event wiring** refers to the process of adding subscribers to an event.
In implementation, this involves adding the subscribers to the invocation list of the 
delegate that is used to tie the event to event handler.
```cs
Event += EventSubscriber;
```

In actuality, this syntax uses **delegate inference**, where the compiler automatically determines
the correct delegate to use. The fuller syntax avoiding the use of this feature would be
```cs
Event += new EventHandler(EventSubscriber);
```

The event is then fired by calling it, but this can only occur from **within** the type in which
it is defined. So it has to be fired from within another of that type's methods.

Anonymous methods and lambdas can also be used after the `+=` operator:
```cs
Event += (s,e) => Console.WriteLine("Subscribing to event!");
```


### Examples
#### Starships
In [ this example ](https://github.com/jasper-zanjani/CSharp/commit/ff3fde8e44b9aa80f5a6efd459bcf5d68d2d02df)
, adapted from a Pluralsight course, the `OnMissionAccomplished` and `OnMissionStatusReport` 
event handlers send two different types of events, respectively: `MissionStatusReport` 
and `MissionAccomplished`. Even though both of these events are `EventHandler` types,
they are actually events.



