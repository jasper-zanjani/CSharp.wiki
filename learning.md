The [ `x:Class` ](https://docs.microsoft.com/en-us/dotnet/desktop-wpf/xaml-services/xclass-directive) directive configures XAML markup compilation to join partial classes between markup and code-behind.
```csharp
namespace Project
{
  public sealed partial class MainPage : Page
  {
    public MainPage()
    {
      this.InitializeComponent();
    }
  }
}
```
```xaml
<Page
  x:Class="Project.MainPage"
  ...>
...
</Page>
```
