## Method
In C++, **methods** refer to functions that are defined within a [class](./Class) or struct. They are used to define the behavior of the [attributes](./Attributes) of that class. Methods can manipulate the class's attributes and perform operations related to the class. Methods in C++ are similar to functions, but they have a specific context: they operate on instances of a class ([objects](./Object)) or the class itself ([static methods](./Static-Keyword)).

### Example
```cpp
class A
{
private:
    // Attributes go here

public:
    // Methods go here
    void myFunc1()
    {// Do something}

    void myFunc2()
    {// Do something}
};
```

### Important Notes
* Methods are functions defined within a class or struct
* Methods are the primary way a user will interact with attributes of a class

### _**Sources:**_
1) https://www.w3schools.com/cpp/cpp_class_methods.asp
2) https://www.codecademy.com/resources/docs/cpp/methods
