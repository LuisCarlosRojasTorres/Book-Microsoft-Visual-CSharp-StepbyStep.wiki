Welcome to the Book-Microsoft-Visual-CSharp-StepbyStep wiki!

## CH01 Welcome to CSharp

## CH02 Working with variables
A Solution file have the `.sln` suffix. A **solution can contain one or more projects** (`.csproj` suffix). 
If you open a project rather than a solution Visual Studio automatically creates a new solution file for it.

`ListBox` control : Displays the list of data:

``` cs
<ListBox x:Name="type" ... SelectionChanged="typeSelectionChanged">
<ListBoxItem> Item1 </ListBoxItem>
<ListBoxItem> Item2 </ListBoxItem>
</ListBox>
```

If a user clicks an item in the list, the `SelectionChanged` event occurs and the `typeSelectionChanged` method invoked.

To search word in the code press `Ctrl + F` and write what are you looking for.

Every data type has a `ToString` method, its purpose is to convert an object to its string representation. For example:

``` cs
double dblVar;
dblVar = 0.123;
value.Text = dblVar.ToString(); 
```




## CH03 Working with variables