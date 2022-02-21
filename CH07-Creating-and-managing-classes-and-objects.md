
## Defining and using a class

``` cs
class Circle{
    int radius;
    double Area(){
        return Math.PI*radius*radius;
    }
}
```

It is created and instantiated as:

``` cs
Circle c;
c = new Circle();
}
```

## Controlling accessibility
There are to keywords for this `public` and `private`. If nothing is declared `private` is assume.

``` cs
class Circle{
    private int radius;
    public double Area(){
        return Math.PI*radius*radius;
    }
}
```

Remember that `fields` in a `class` are automatically initialized to `0`, `false` or `null`.

### Working with constructors
A `constructor` is a special method that runs automatically when you create an instance of a class.
It has the same name as the class, it can take parameters, but it cannot `return` a value.

Every class must have a constructor. If you don't write one, the comiler automatically generates a default constructor for you.
``` cs
public Circle(){
    radius = 0;
}
```

As all the methods it can be overloaded because `constructor` are also methods.

``` cs
class Circle{
    private int radius;
    public Circle(){
        radius = 0;
    }
    public Circle(int initialRadius){
        radius = initialRadius;
    }
    public double Area(){
        return Math.PI*radius*radius;
    }
}
```

### Partial classes
You can split the source code of a `class` in many files using the `keyword` `partial`.
For example to split the `Circle` class in two files `Circle1` and `Circle2`

First File
``` cs
//File: Circle1.cs
partial class Circle{
    public Circle(){
        this.radius = 0;
    }
    public Circle(int initialRadius){
        this.radius = initialRadius;
    }
}
```
Second File
``` cs
//File: Circle2.cs
partial class Circle{
    private int radius;
    public double Area(){
        return Math.PI*this.radius*this.radius;
    }
}
```
### TODO Comments
Visual Studio recognizes this form of comment, and you can quickly locate them anywhere in an app by usin the `Task List window`.

``` cs
// TODO: Do something
```

## Understanding `static` methods and data
Not all methods naturally belong to an instance of a class. 

``` cs
class Math{
    public static double Sqrt(double value){
        `...`
    }
}
```

The keyword `static` let you call this method without instantiating an `object`.
``` cs
double squareRoot = Math.Sqrt(9);
// squareRoot is equal to 3.0
```

### Creating a shared field
Defining a field as `static` makes it possible for you to **create a single instance of a field that is shared among all objects created from a single class**.

``` cs
class Circle{
    private int radius;
    public static int NumCircles = 0; //static variable shared with all the Circle objs

    public Circle(){
        this.radius = 0;
        NumCircles++;
    }
    public Circle(int initialRadius){
        this.radius = initialRadius;
        NumCircles++;
    }
}
```
### Creating a `static` field by using the `const` keyword
By prefixing the field with the `const` keyword, you can declare that a field is `static` but that is value can never change.
A `const` field does not use the `static` keyword in its declaration but is nevertheless `static`.

``` cs
class Math{
    //...
    public const double PI = 3.14159265;
    //...
}
```

### Understanding `static` classes
A `static` class can contain only `static` members. Its purpose is to act as a holder of utility methods and fields. A `static` class cannot contain any instance data or methods.

Static `using` statements **enable you to bring a class into scope and omit the class name when accessing static members**.
Note the use of `using static` 

``` cs
using static System.Math;
using static System.Console;
    //...
    double root = Sqrt(99.9);
    WriteLine($"Result is {root}");
    //...
}
```

## Anonymous classes
It is a class that **does not have a name** (quite handy when using query expressions).