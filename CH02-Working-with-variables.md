
## Understanding statements
- Statement: command that performs an action.  
- Syntax: Set of rules describing format and construction of statements.  
- Semantics: the specifications of what statements **do**.  
- C# is free format, which means that white space is no significant except as a separator.  

## Using Identifiers  

Identifiers ae names that you use to identify the elements in your programs (e.g. classes, methods, namespaces and variables).
Rules:

- Only letters (uppercase and lowercase), digits, and underscore characters.
- Must start with a letter or an underscore.

### Naming variables
Rules:      
- Do not start with underscore!
- Do not create identifiers that differ only by case.
- Start the name with lowercase letter
- In a multi-word identifier, start the second and each subsequent word with an uppercase leter. (*camelCase* notation).

### Declaring variables
You must declare `type` and `name of a variable.`

- C# does not allow `implicit variable declarations` (like python, Visual Basic and so on).
- **definite assignment rule** : C# does not allow you to use an unassigned variable. You must assign a value to a variable before you can use it (otherwise the program will not compile).

### Specifying numeric values
To assign a value to a `float`, `long` and `decimal`, you have to add a specific suffix as showed below:

``` cs
float floatVariable = 0.42F;
long longVariable = 42L;
decimal decimalVariable = 0.42M;
double doubleVariable = 0.42; // No sufix for him!
```

On the other side, `string` and `char` variables are denoted by:

``` cs
char charVariable = 'R';
string stringVariable = "Rufo";
```

### Using arithmetic operators

#### The + operator
Concatenate string values.

The `.Net Framework` provides a method `Int32.Parse` to convert a string value to an integer.
The CS lenguage permits to use remainder operator wit `float` and `double` values `7.0%2.4` returns `2.2`.
#### String interpolation
The $ symbol at the start of the string indicates that it is an interporlated string and thtat any expression between the `{` and `}` characteres should beevaluated and the result substituted in their place. Its performance is better than `+` operator.

``` cs
Console.WriteLine("Hello"+userName.Text);
Console.WriteLine($"Hello {userName.Text}");
```



