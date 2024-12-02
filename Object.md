## Object(s)

In C++, **objects** are instances of [classes](./Class) with state or in other words, have been instantiated. An object is created based on a class definition and can interact with other objects through its [methods](./Method). Objects can be created on the stack (with automatic lifetime) or on the heap (dynamically allocated using the `new` keyword). Each object holds its own copy of the class [attributes](./Attributes) and can invoke the class’s methods to manipulate its state.

```cpp
class A
{
    // Attributes
    int x;
    char y;

public:
    // Default constructor method
    A(): x(0), y('A') {}
};

int main()
{
    A object; // This creates an object named `object` that is of data type `A`

    return 0;
}
```

### Important Notes
* Objects only exist once instantiated, and are based off of a class definition
* Objects retain their own set of attributes and methods which are derived from the class definition

### Sources:
1) https://www.w3schools.com/cpp/cpp_classes.asp
2) https://en.cppreference.com/w/cpp/language/object