```c#
using ColoredConsole;
// ...
ColorConsole.WriteLine("Hello ".Yellow(), "world!".Cyan());
ColorConsole.WriteLine(
    "It's so easy to add some ", "color".Red(), " to your console.");
ColorConsole.WriteLine(
    "Even ", "dynamically!".Color((ConsoleColor)new Random().Next(1, 14)));

var text = new [] {"You can even use ", "masking".Magenta(), "."};
ColorConsole.WriteLine(text.Coalesce(ConsoleColor.DarkYellow));
ColorConsole.WriteLine(text.Coalesce(ConsoleColor.DarkCyan));
```

![Output](http://i.imgur.com/tmCFFgp.png)

```c#
using ColoredConsole;
// ...
ColorConsole.WriteLine("Now set ".Yellow().OnBlue(), "the background color too!".Cyan().OnMagenta());
var text = new[] {"With or without ", "masking".Magenta().OnDarkMagenta(), "."};
ColorConsole.WriteLine(text.Coalesce(ConsoleColor.DarkYellow));
ColorConsole.WriteLine(text.Coalesce(ConsoleColor.DarkCyan, ConsoleColor.DarkRed));
```
![release0 2 0](https://cloud.githubusercontent.com/assets/1118347/4981816/d39aa40a-690c-11e4-9139-cd109cc84716.PNG)