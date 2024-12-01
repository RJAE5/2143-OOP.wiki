## Constructors
When instantiating a [class](./Class), the **Constructor** is the first [method](./Method) to get called, and is done so automatically. The Constructor creates that [object](./Object) by assigning the attributes a value and giving them state. All constructors have the same name as the class, so a class named `Person` would have a constructor named `Person()`. There are various types of constructors: Default, overloaded, and copy, which are typically differentiated by their parameter list or how they are invoked.

### Default Constructor
The simplest type of constructor. Default constructors assigns hard-coded values to each [attribute](./Attributes) and has nothing in the parameter list when declaring the method. 

### Example
This class has a default constructor which assigns the attributes to hard-coded values.
```cpp
class Example
{
    int x;
    char y;

public:
    Example() // Same name as class and empty parameter list
    {
        x = 0;
        y = 'A';
    }

    // Getter methods
    int getx() {return x;)
    char gety() {return y;}
};

int main()
{
    Example test; // Creating an object of type `Example` and naming it `test`
    std::cout << test.getx() << std::endl;
    std::cout << test.gety();
}
```
The output of this snippet would be the hardcoded values as seen in the default constructor:
```
0
A
```

### Overloaded Constructor
Also known as a "Parametrized Constructor", this type of constructor is the most versatile and makes use of [overloading](./Overloading). These can take values when instantiating the class and assign each value to their respective attributes. Overloaded constructors are dependent on the order and number of parameters which they are defined with, which is a key aspect of overloading. This also indicates that there can be a great number of overloaded constructors depending on how many attributes a class makes use of.

### Example
The following example showcases a `Book` class which has two parameters: `year` and `title`. There are 3 overloaded constructors to be able to make a book with both the year and title, only the year, or only the tile.
```cpp
class Book
{
   int year;
   string title;

public:
    Book(int y, string t) // An overloaded constructor taking both parameters of a book
    {
        year = y;
        title = t;
    }

    Book(int y) // An overloadd constructor taking only the year of a book and assigning the title to a hard-coded value
    {
        year = y;
        title = "No Title";
    }

    Book(string t) // An overloaded constructor taking only the title of a book and assigning the year to a hard-coded value
    {
        year = 2024;
        title = t;
    }

    int getYear() {return year;}
    int getTitle() {return title;}
};

int main()
{
    Book book1(1937, "Of Mice and Men"); // Creating a Book with both parameters
    Book book2(1990)                     // Creating a Book with only a year
    Book book3("The Lord of the Rings"); // Creating a Book with only a title

    std::cout << book1.getYear() << " " << book1.getTitle() << std::endl;
    std::cout << book2.getYear() << " " << book2.getTitle() << std::endl;
    std::cout << book3.getYear() << " " << book3.getTitle() << std::endl;
}
```
The output of this snippet would be `book1`'s custom values followed by `book2`'s custom year followed by the hard-coded default title and vise versa for `book3`
```
1937 Of Mice and Men
1990 No Title
2024 The Lord of the Rings
```

### Copy Constructors
When instantiating a class and setting it equal to an already existing object of the same class, a **copy constructor** is used to assign all of the values from the already existing object to the newly created object. These constructors are typically unnecessary to make because the system can do it automatically. However, if a class utilizes pointers, a copy constructor should be made by the user because the system does does poorly when handling pointers.
A copy constructor is distinguished by passing in the address of the class data type: `ClassName (ClassName& copied)`

### Example
The following example describes an object of type `Line` and utilizes a copy constructor to create an identical but separate object of type `Line`.

```cpp
class Line 
{
private:
    int *ptr;

public:
    int getLength();
    Line(int len);              // simple overloaded constructor
    Line(const Line &obj);      // copy constructor
};

// Member functions definitions including constructor
Line::Line(int len) 
{
    std::cout << "Normal constructor allocating ptr" << std::endl;
   
    // allocate memory for the pointer;
    ptr = new int;
    *ptr = len;
}

Line::Line(const Line &obj) 
{
    std::cout << "Copy constructor allocating ptr." << std::endl;
    ptr = new int;
    *ptr = *obj.ptr; // copy the value
}

int Line::getLength() 
    {return *ptr;}

void display(Line obj) 
{
   std::cout << "Length of line : " << obj.getLength() << std::endl;
}

// Main function for the program
int main() 
{
    Line line1(10);

    Line line2 = line1; // This calls copy constructor

    display(line1);
    display(line2);

    return 0;
}
```
> Code adapted from [Tutorialspoint](https://www.tutorialspoint.com/cplusplus/cpp_copy_constructor.htm)

The code snippet produces the following output which indicates the `line2` object was made using the copy constructor:
```
Normal constructor allocating ptr
Copy constructor allocating ptr.
Copy constructor allocating ptr.
Length of line : 10
Copy constructor allocating ptr.
Length of line : 10
```

### Constructor General Important Notes
* Constructors are generally declared in the public section, though it is possible for them to be declared in both protected and private sections.
* Constructors do not return values, hence they do not need a return type.
* Constructors can be defined outside of the class as seen in the copy constructor example, however, they still must be declared within the class.

### _**Sources:**_
1) https://www.geeksforgeeks.org/constructors-c/
2) https://www.tutorialspoint.com/cplusplus/cpp_copy_constructor.htm
3) https://learn.microsoft.com/en-us/cpp/cpp/constructors-cpp?view=msvc-170

## Destructors
When an object is no longer needed and the memory it occupies needs to be freed up, a **destructor** is used. This member function has the same name as the class, but with the important distinction that it is preceded by a tilde: `~`. Contrary to constructors, there can only exist a single destructor for each class and there is no such thing as an overloaded or copy destructor. 
Destructors are automatically called when the object goes out of scope, that is when:
* The function ends
* The program ends
* The delete operator is called

Additionally, the destructor method can be called explicitly by using the dot operator similar to a normal method: `objectName.~className();`

### Example
```cpp
class Test 
{
public:
    // User-Defined Constructor
    Test() {std::cout << "Constructor executed" << std::endl;}

    // User-Defined Destructor
    ~Test() {std::cout << "Destructor executed" << std::endl;}
};

main()
{
    Test t;

    return 0;
}
```
> Code adapted from [GeeksForGeeks](https://www.geeksforgeeks.org/destructors-c/)

The snippet shows that the constructor is executed and the destructor is executed after, when the program ends:
```
Constructor executed
Destructor executed
```

### Important Notes
* The system automatically creates a destructor but it is good practice to manage the deletion of objects as a user to ensure it happens when it is supposed to
* Similar to constructors, destructors do not have a return type, and are the same name as the class, but MUST be preceded by a tilde: `~` to indicate that method as a destructor

### _**Sources:**_
1) https://www.geeksforgeeks.org/destructors-c/
2) https://learn.microsoft.com/en-us/cpp/cpp/destructors-cpp?view=msvc-170

