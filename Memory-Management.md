## Memory Management
In C++, memory management is a critical aspect of programming, as it allows for manual control over memory allocation and deallocation. Memory can be allocated on the stack (for local variables created at compile time) or on the heap (using dynamic memory allocation with `new` and `delete` operators for variables created during runtime). 

Proper management is essential to avoid memory leaks (failure to release memory) and dangling pointers (pointers that reference freed memory). Deciding what style of memory management to use is also essential to determining which type of [polymorphism](./Polymorphism) that your program will run.

### Example
```cpp
class MyClass 
{
public:
    MyClass() 
    {
        std::cout << "Constructor: MyClass object created." << std::endl;
    }
    
    ~MyClass() 
    {
        std::cout << "Destructor: MyClass object destroyed." << std::endl;
    }

    void display() 
    {
        std::cout << "Display: MyClass object is active." << std::endl;
    }
};

int main() 
{
    // Stack Memory Example: Local object
    MyClass obj1;  // Allocated on the stack, automatically destroyed at the end of the scope
    obj1.display();

    // Heap Memory Example: Dynamic allocation using 'new' and manual deallocation with 'delete'
    MyClass* obj2 = new MyClass();  // Allocated on the heap
    obj2->display();
    delete obj2;  // Manually deallocate memory

    return 0;
}
```

### Important Notes
* Memory management determine the type of polymorphism your program uses.
* Dynamic memory management requires extra care to not fill up the heap memory.

### _**Sources:**_
1) https://www.programiz.com/cpp-programming/memory-management
2) https://www.simplilearn.com/tutorials/cpp-tutorial/cpp-memory-management