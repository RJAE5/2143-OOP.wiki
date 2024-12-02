## Instantiate
In OOP, the process of using a [class](./Class) definition to create an instance/[object](./Object) is to **instantiate** the class. That is, reserving the physical space in memory of the instance's [attributes](./Attributes) and associated [methods](./Method). In other words, instantiating is giving state to an object based on a class definition.

### Example
```cpp
class A
{
    int x;
    char y;

public:
    A(): x(0), y('A')
};

int main()
{
    A a;  // This line instantiates class `A`
}
```

### Important Notes
* A class is similar to a blueprint, an object is similar to the finished project, then instantiating is the building process

### _**Sources:**_
1) https://www.techtarget.com/whatis/definition/instantiation
