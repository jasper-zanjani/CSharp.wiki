:point_right: [Lambda expressions](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions)

A **lambda expression** can have two forms, both of which use the [ **lambda declaration operator** ](Operators) `=>`:
- **Expression lambda**
- **Statement lambda**

```cs
//Expression lambda
(input-parameters) => expression

//Statement lambda
(input-parameters) => { statements }
```
Anonymous [event handlers](Events) can be reformulated as lambdas to reduce code complexity.
```cs
SubmitButton.Click += delegate(object sender, EventArgs e)
{
  MessageBox.Show("Button Clicked");
}

// Using a (statement) lambda:
SubmitButton.Click += (s,e) => MessageBox.Show("Button Clicked");
```
