## Creating Methods
Is a named sequence of statements. 

``` css
returnType methodName (parameterList){
    // method body statements go here
}
```

CS does not support `global` methods.

### Using expression-bodied methods

- Use the `=>` operator to reference the expression
- Absence of a `return` statement.
- The value of the expression is used aas the `return` value.

``` cs
int addValues(int a, int b) => a + b;
void printName(string name) => Console.WriteLine($"The name is {name}");
```

### Applying scope
Scope is simply the region of the program in which that variable is usable.

- Variable local scope: a variable inside the braces `{ ... }` of a method.
- Defining class scope a variable defined in a `class` is called a `field`.

### Overloading
When two identifiers have the same name and are declared in the same scope. 
Is primarily useful when you need to **perform the same operation on different data types**

### Nesting methods
It is possible to create helper methods by nesting them inside that large method that uses them.

``` cs

long CalculateFactorial(string input){
    int inputValue = int.Parse(input);
    long factorial(int dataValue){
        if(dataValue == 1){
            return 1;
        }else{
            return dataValue*factorial(dataValue-1);
        }
    }

    long factorialValue = factorial(inputValue);
    return factorialValue;
}
```

### Using optional parameters and named arguments
You specify that a parameter is optional when you define a method by providing a default value for the parameter.

Remember: You MUST specify all mandatory parameter before any oprional parameters.

``` cs
void optMethod(int a, double b=0.0, string c="rufo"){

}
```

Vith CS you can also specify parameters by name.

``` cs
// Parameters by name with same order
optMethod(a: 7, b: 8.0, c: "Lori");

// Parameters by name with alternative order
optMethod(a: 5, c: "Rufo");
```