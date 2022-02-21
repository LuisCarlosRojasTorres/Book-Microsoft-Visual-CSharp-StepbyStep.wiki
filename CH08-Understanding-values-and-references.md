## Copying value type variables and classes
The following variable types `int`, `float`, `double` and `char` are collectively called `value` types. These types have a fixed size and when you declare it, the compiler generates code that allocates a block of memory big enough to hold a corresponding value.

Classes are handled differently. When you declare a `class` variable, the compiler does not generate code that allocates a blosck of memory to hold it; all it does is assign a small piece of memory that can potentially hold the address of (or a reference to) another block of memory containing the `class` variable. The memory for the actual `object` is allocated only when the `new` keyword is used to create the object. A `class` is an example of a `reference` type.

## Using `ref` and `out` parameters

### Creating `ref` parameters
Passes the parameter by reference

``` cs
static void doIncrement(ref int param){
    param++;
}
static void Main(){
    int arg = 42
    doIncrement(ref arg);
    Console.WriteLine(arg);
}
```
The code increment the value 42 to 43 then it prints 43. The argument was modified because was passed `by Reference`.

## Creating `out` parameters
It is used when you wan the method itself to initialize the parameter. When you pass an `out` parameter to a method, the method **must** assign a value to it before it finishes or return.

``` cs
static void doInitialize(out int param){
    param = 42; //Sets a value to param before finishing
}
static void Main(){
    int arg;                // not initialize
    doInitialize(out arg);  // sets a value to arg
    Console.WriteLine(arg); //prints 42 
}
```

Another way to do this is combine the declaration of an `out` variable with its use as a parameter.
``` cs
static void Main(){
    doInitialize(out int arg);  // declare args and then sets a value to arg
    Console.WriteLine(arg); //prints 42 
}
```