You can bind a RelayCommand when a FrameworkElement is loaded on the UI.
You can pass any custom parameter to the command.

In the example below, the command LoadedCommand is executed when the Grid is loaded from the UWP engine.

```<Grid DataContext="{StaticResource featuresVm}"
  curanza:FrameworkElementHelper.LoadedCommand="{Binding LoadedCommand}"
  curanza:FrameworkElementHelper.LoadedCommandParameter="1">```

You can bind a RelayCommand when the user double-tap any FrameworkElement on the UI.
You can pass any custom parameter to the command.