**ListView** can be used to display a list of items.
It is an [ItemsControl](https://docs.microsoft.com/en-us/uwp/api/windows.ui.xaml.controls.itemscontrol?view=winrt-19041)
so it exposes properties like `Items`.
- Items.Clear
- Items.Remove
```cs
private void ButtonDeleteCustomer_Click(object sender, RoutedEventArgs e)
{
  var customer = customerListView.SelectedItem as Customer;
  if (customer != null)
  {
    customerListView.Items.Remove(customer);
  }
}
```
- SelectedItem
```cs
private void ButtonAddCustomer_Click(object sender, RoutedEventArgs e)
{
  var customer = new Customer { FirstName = "New" };
  customerListView.Items.Add(customer);
  customerListView.SelectedItem = customer;
}
```

