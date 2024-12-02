## Generics and Templates
In C++, **generics** are achieved through **templates**, which allow writing functions and [classes](./Class) that can operate on any data type. Templates enable code reuse and type independence, letting the same function or class work with different data types without duplicating the code. This is particularly useful for creating libraries and frameworks that need to handle a variety of data types while maintaining type safety.

### Function Templates
A function template allows you to write a function that can operate on any data type, with the compiler generating the appropriate code based on the data type when the function is called. The template is defined with the `template` keyword, followed by a type parameter (typically T), which is a placeholder for any type.

### Example
In this example, `T` can be any data type. The function `add(T a, T b)` works with any type that supports the `+` operator (e.g., `int`, `float`, `double`, `std::string`, etc.).
```cpp
template <typename T>
T add(T a, T b) 
{
    return a + b;
}
```

### Class Templates
A class template allows you to create classes that can operate with any type, making the class flexible and reusable. Just like function templates, you define a placeholder type `T` that will be substituted with an actual type when an object of the class is instantiated.

### Example
In this example, the `Box` class can store any data type in the `value` attribute. When you create an instance of `Box`, you specify the type.
```cpp
template <typename T>
class Box 
{
private:
    T value;  // Can store any type
public:
    void setValue(T val) {value = val;}
    T getValue() {return value;}
};
```

### Other Uses
Templates have a variety of other benefits such as:
* Specialization: Handling different data types in special circumstances
* Non-Type Parameters: Templates can accept values or expressions
* Argument Deduction: In some circumstances, C++ can determine he type arguments automatically

### Important Notes
* Templates enable the creation of generic functions and classes that work with any data type.
* Templates are resolved at compile time improving efficiency

### _**Sources:**_
1) https://www.geeksforgeeks.org/templates-cpp/
2) https://learn.microsoft.com/en-us/cpp/cpp/templates-cpp?view=msvc-170
