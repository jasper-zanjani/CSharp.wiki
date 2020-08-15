Feature | `base()`| `super()`
:--- | :--- | :---
**Constructor**&#10;Both languages feature a keyword that allows a subclass to access its direct parent.&#10;Whereas in Python the terms **superclass** and **subclass** are used, in C# the terms **base class** and **derived class** seem to be preferred. | <pre>class BaseClass&#10;{&#10;  private BaseClass { }&#10;}&#10;class DerivedClass : BaseClass&#10;{&#10;  public DerivedClass() : **base()** { }&#10;}</pre> | <pre>class BaseClass:&#10;  def \_\_init\_\_(self):&#10;    pass&#10;&#10;class DerivedClass:&#10;  def \_\_init\_\_(self):&#10;    **super()**.\_\_init\_\_()</pre>
In C# the term **enumeration** refers to the process of successively returning individual values.&#10;In Python, the term **iteration** is referred to the same thing, and **iterable** refers to an object that can be iterated, or parsed out into sub-elements. | **`IEnumerable`**&#10;The `IEnumerable` [ interface ](Interface) implements enumeration. | Any object that exposes the `__iter__()` and `__next__()` **dunder** methods are iterable.
List length | `List<T>.Count` | `len(List)`
JSON | The [ Newtonsoft.Json ](https://www.nuget.org/packages/Newtonsoft.Json/) package must be installed, which includes the `Newtonsoft.Json` namespace.

