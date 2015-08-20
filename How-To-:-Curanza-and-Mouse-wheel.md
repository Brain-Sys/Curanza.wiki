You can bind a RelayCommand when the user use the mouse wheel over any UIElement of the UI.

In the example, the commands DownCommand and UpCommand are executed when the user use the mouse.
Two different integer parameters are passed (5 for DownCommand and 20 for UpCommand).

```<Border Background="Red" Margin="32" curanza:Wheel.DownCommand="{Binding DownCommand}" curanza:Wheel.DownCommandParameter="5" curanza:Wheel.UpCommand="{Binding UpCommand}" curanza:Wheel.UpCommandParameter="20" />```