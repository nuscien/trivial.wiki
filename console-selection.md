# Selection

A console component to let user select an item in a specific list.

In `Trivial.Console` namespace of `Trivial.dll` [library](./console).

## Selection

You can have a way to list a lot of items so that user can select one of them just by arrow key.

```csharp
var Main(string[] args)
{
    // Create an instance for adding items and setting options.
    var col = new Selection<string>();

    // Add some items. For each item, you can set a string value,
    // an additional data, an additional displayed title and an additional hot key.
    col.Add("char a", "a", "char [a]", 'a');
    col.Add("char b", "b", "char [b]", 'b');
    for (var i = 0; i < 120; i++)
    {
        col.Add("num " + i, i.ToString());
    }

    // You can define a question string after the list.
    col.Question = "Please select one: ";

    // We can define the colors of the item selected.
    col.SelectedForegroundColor = ConsoleColor.White;
    col.SelectedBackgroundColor = ConsoleColor.Blue;

    // The selected item will also be displayed after the question string.
    // So you can define its color.
    col.DefaultValueForegroundColor = ConsoleColor.Cyan;

    // At the end of the list, the tips will be displayed before user press any key.
    // There is a default value and you can customize it.
    // And you can disable it by set it as null.
    col.Tips = "Tips: You can use arrow key to select and press ENTER key to continue.";

    // Then you can define its color.
    col.TipsForegroundColor = ConsoleColor.Yellow;

    // You can define the prefix for the item and the one selected.
    col.SelectedPrefix = "√ ";
    col.Prefix = " ";

    // You can define the column count for the list.
    col.Column = 5;

    // You can define the maximum rows to displayed.
    // A paging will be displayed if the count of the list is greater than it.
    col.MaxRow = 10;

    // Press ESC can cancel this selection.
    // But you can enable the manual way by set a manual question
    // so that user can type the words directly.
    col.ManualQuestion = "Type: ";

    // Write it to the standard output stream and wait for user selection.
    var result = LineUtilities.Select(col);

    // You can get the result.
    Console.WriteLine("The result is {0}.", result.Value);
}
```
