Windows has a long history of introducing UI frameworks to facilitate the creation of GUI applications
- **MFC** (1992) was based on Native C++
- **WinForms** (2002) was based on .NET Framework
- **WPF** (2006) was also based on .NET Framework
- [**UWP XAML**](XAML) (2012) was based on C++ and .NET
- **WinUI 2** contains controls and styles for UWP Apps
- **WinUI 3** (2020) is meant to provide a UX framework for both Win32 and UWP applications <sup>[YouTube](https://youtu.be/1ZBMHFoMVAs)</sup>
In possibly related news, Microsoft announced **Project Reunion** to roll back this fragmentation, which originated in Windows 8, and merge Win32 and UWP platforms. <sup>[How-To Geek](https://www.howtogeek.com/673351/microsoft-will-merge-uwp-and-win32-apps-with-project-reunion/ "Microsoft will merge UWP and Win32 apps with Project Reunion")</sup>

### MVVM
**MVVM** is short for **Model-View-ViewModel** and represents an architectural pattern for programming graphical applications.
In MVVM, the **ViewModel** is essentially a Model for the View, meaning that it is a class with properties that represent the state of the View.
<sup>[YouTube](https://www.youtube.com/watch?v=fo6rvTP9kkc)</sup>

MVVM is distinct from **code-behind** which is difficult to unit-test because the code is tightly coupled to the view.

Implementing MVVM in a C# project would entail
- gathering .xaml files into a Views/ folder
- refactor code such that the ViewModel is abstracted away from the framework implementation.
