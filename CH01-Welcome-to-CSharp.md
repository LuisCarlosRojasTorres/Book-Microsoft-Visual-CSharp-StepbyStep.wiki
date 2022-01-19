
C# is a case-sensitive language.
Intellisense shows a list of all the *C#* keywords and data types that are valid in this context.

``` cs

//  Comment

/*
    Multiline Comment
*/
```
## Using namespaces

`Namespaces` help solve this problem by creating a containter for items such as classes. Two classes with the same name will note be conduses with each other if they live in in different `Namespaces`.

It is a good practice to define all your classes in `Namespaces`. Then you can use the `using` directive.

``` cs
System.Console.WriteLine("Hi Rufo");

// Can be replaced by :
using System
Console.WriteLine("Hi Rufo");
```

If a `using` directive appears in color gray, that means that it is not currently used by the application and you can safely deleted it.

### Namespaces and assemblies
Classes are compiled into `assemblies`. An `assemblies` is a file that ussually has the `.dll` file name extension. An `assembly` can contain many classes however its better split your classes un many `assemblies` (If they were all held in the same `assembly`, this `assembly` would be huge and difficult to maintain). 

There is not necessarily a 1:1 equivalence between an `assembly` and a `namespace`. A single `assembly` can contain classes defines in many `namespaces`, and a single `namespace` can span multiple `assemblies`.
All these references to `assemblies` are located at `References folder`.

#### Adding a new reference to an assembly
1. Right-click the Reference folder.
2. Add Reference

## Creating a graphical application
Visual Studio has templates to implement an **Universal Windows Platform** application, also called as **UWP app**.

The `User Interface` (UI) has two view modes:
- Design view: Drag and drop.
- Code view: `XAML` (eXtensible Application Markup Language) code (similar in syntax to XML files).

#### Common XAML Controls Section
- `TextBlock`: Similar to Label.
- `TextBox`: Similar to EditText.

The text size is measured in **points** `pt`, where 1 points is equal to 1/72 of an inch.

### Examining an UWP App

If we explore the `MainPage.xaml.cs`, we will see many `using` directives, the `MainPage` class definition and its empty constructor `MainPage()` calling `InitializeComponent()` method. But where is the `Main` method? and how the form gets displayed when the app run?

In UWP apps, the `App.xaml` file provides the entrey point at which the application starts running. If we look at `App.xaml.cs` code:

``` cs

protected override void OnLaunched(LaunchActivatedEventArgs e){
/*
    1. Creates a new Frame Object
    2. Displays the MainPage form in this frame
    3. Activates this frame
*/
}
```

This method runs when app starts.
