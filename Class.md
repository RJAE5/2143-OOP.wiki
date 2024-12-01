## Classes

The fundamental building block of object-oriented programming, especially in C++, is known as a **Class**. These customizable data types allow you to bundle primitive types as well as other user-defined types into one package via the concept of [encapsulation](./Encapsulation). Additionally, classes contain functions that operate on the separate data items, these are known as [methods](./Method).

A class makes use of [access modifiers](./Access-Modifiers) to accomplish data hiding or [abstraction](./Abstraction). Typically, all of the attributes and helper functions are held in the "private" or "protected" sections while methods are located in the "public" section to be access from anywhere in the program. In the most basic classes, these methods include [constructors and destructors](./Constructors-and-Destructors), setters (manipulating the data), and getters (returning the data).

### Example
Classes can be used to describe general items that have a lot of features, especially if they are prone to changing. The following example depicts how a class might be used to describe a person.
```cpp
class Person
{
private:  // These are only accessible from within the class
    string name;
    int age;
    char gender;
    string SSN;
    string occupation;

public:  // These can be called from anywhere in the program
    Person()  // Default constructor
    {
        name = "John Doe";
        age = 35;
        gender = 'M';
        SSN = "000-000-0000";
        occupation = "Computer Scientist";
    }

    void setAge(int a) // Generic setter
    {age = a;}

    char getGender() // Generic getter
    {return gender;}
};
```

### Important Notes
* Instantiating a class by using the data type makes an [object](./Object) which will have it's own set of attributes attached with it. 
* There are many types of classes, such as [abstract](./Abstract-Class), [interfaces](./Interface), and [concrete classes](./Concrete-Class)
* Classes can [inherit](./Inheritance) from other classes which allows derived classes to access methods and attributes from the base class
* The default access level of a class is `private`, subsequently, beginning the main body of a class with `private:` is redundant.
     * This is contrary to a struct where the default access level is `public`.

### _**Sources:**_
1) https://www.w3schools.com/cpp/cpp_classes.asp
2) https://www.geeksforgeeks.org/c-classes-and-objects/