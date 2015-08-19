You can bind a RelayCommand when the user performs an hold gesture over any UIElement.
Optionally you can pass any parameter to the command.

See the example below.

```<Border curanza:Hold.Command="{Binding Command}" curanza:Hold.CommandParameter="1" />```