- [Newtonsoft.Json](#newtonsoftjson)
- [System.Threading](#systemthreading)
- [System.Threading.Tasks](#systemthreadingtasks)
- [Windows.Foundation](#windowsfoundation)
- [Windows.Storage](#windowsstorage)
- [Windows.UI.ViewManagement](#windowsuiviewmanagement)
- [Windows.UI.Xaml.Markup](#windowsuixamlmarkup)

#### [Newtonsoft.Json](https://www.newtonsoft.com/json/help/html/N_Newtonsoft_Json.htm)
- [ JsonConvert ](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonConvert.htm)

#### [System.Random](https://docs.microsoft.com/en-us/dotnet/api/system.random?view=netcore-3.1)
```cs
Random randint = new Random();
int value = randint.Next(3, 9);
```
#### [System.Threading](https://docs.microsoft.com/en-us/dotnet/api/system.threading?view=netcore-3.1)
- [Thread](https://docs.microsoft.com/en-us/dotnet/api/system.threading.thread?view=netcore-3.1)
  - Sleep
```cs
System.Threading.Thread.Sleep(1000);
```
- ThreadLocal
- ThreadStart
- ParameterizedThreadStart
#### [System.Threading.Tasks](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks?view=dotnet-plat-ext-3.1)
- [ Task.Parallel ](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel?view=netcore-3.1)
  - [ Parallel.Invoke ](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel.invoke?view=netcore-3.1)
`Invoke()` method accepts `Action` delegates and creates a `Task` for each of them.
```csharp
static void Task1() {
  Thread.Sleep(1000);
}
static void Task2() {
  Thread.Sleep(2000);
}
static void Main(string[] args) {
  Parallel.Invoke(() => Task1(), () => Task2());
  Console.WriteLine("Finished processing.")
  Console.ReadKey();
}
```
  - [ Parallel.ForEach ](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel.foreach?view=netcore-3.1)
  - [ Parallel.For ](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel.for?view=netcore-3.1)
#### [Windows.Foundation](https://docs.microsoft.com/en-us/uwp/api/windows.foundation?view=winrt-19041)
- IAsyncOperation
  - StorageFolder
    - CreateFileAsync
    - TryGetItemAsync
  - StorageFile
    - OpenAsync
#### [Windows.Storage](https://docs.microsoft.com/en-us/uwp/api/windows.storage?view=winrt-19041)
- [StorageFolder](https://docs.microsoft.com/en-us/uwp/api/windows.storage.storagefolder?view=winrt-19041)
  - [TryGetItemAsync ](https://docs.microsoft.com/en-us/uwp/api/windows.storage.storagefolder.trygetitemasync?view=winrt-19041)
- [ApplicationData](https://docs.microsoft.com/en-us/uwp/api/windows.storage.applicationdata?view=winrt-19041)
#### [Windows.UI.ViewManagement](https://docs.microsoft.com/en-us/uwp/api/windows.ui.viewmanagement?view=winrt-19041)
- [ApplicationView](https://docs.microsoft.com/en-us/uwp/api/windows.ui.viewmanagement.applicationview?view=winrt-19041)
  - [PreferredLaunchViewSize](https://docs.microsoft.com/en-us/uwp/api/windows.ui.viewmanagement.applicationview.preferredlaunchviewsize?view=winrt-19041#Windows_UI_ViewManagement_ApplicationView_PreferredLaunchViewSize) 
Gets or sets the size that the app launches with when the ApplicationView.PreferredLaunchWindowingMode 
property is set to PreferredLaunchViewSize, except in cases where the system manages the window size directly.
  - [PreferredLaunchWindowingMode](https://docs.microsoft.com/en-us/uwp/api/windows.ui.viewmanagement.applicationview.preferredlaunchwindowingmode?view=winrt-19041#Windows_UI_ViewManagement_ApplicationView_PreferredLaunchWindowingMode)
Gets or sets a value that indicates the windowing mode the app launches with.
#### [Windows.UI.Xaml.Markup](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.markup?view=winrt-19041)
- [ContentPropertyAttribute](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.markup.contentpropertyattribute?view=winrt-19041)
Indicates which property of a type is the XAML content property.
```cs
[ContentProperty(Name = nameof(Customer))]
public sealed partial class CustomerDetailControl : UserControl
{
  public CustomerDetailControl()
  {
    this.InitializeComponent();
  }
}
```
