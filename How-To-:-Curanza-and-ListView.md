You can bind a RelayCommand when the user clicks on a element inside a ListView. Internally the RelayCommand is executed when the ListView raises the ItemClick event. You cannot pass a custom parameter to the command, because the clicked item is automatically used and sent to the RelayCommand.

In this example, the command GetDetailCommand is executed when the user clicks on an item contained in the ListView.
The clicked item is passed to the command.

```<ListView ItemsSource="{Binding Items}"
  curanza:ListViewBaseHelper.ItemClickCommand="{Binding GetDetailCommand}">```