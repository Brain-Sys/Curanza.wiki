You can bind a RelayCommand when a TextBox content matches a specified regular expression.

In the example, the command RegexCommand is executed when the user insert only one digit.

```<TextBox Text="insert a digit to execute the command"
		 curanza:TextBoxHelper.RegexCommand="{Binding RegexCommand}"
		 curanza:TextBoxHelper.RegexExpression="[0-9]"
		 curanza:TextBoxHelper.RegexCommandParameter="parameter 1"/>```

In the example, the command RegexCommand is executed when the user insert three upper-case letters.

```<TextBox Text="insert three upper case letters to execute the command"
		 curanza:TextBoxHelper.RegexCommand="{Binding RegexCommand}"
		 curanza:TextBoxHelper.RegexExpression="[A-Z][A-Z][A-Z]"
		 curanza:TextBoxHelper.RegexCommandParameter="parameter 2"/>```