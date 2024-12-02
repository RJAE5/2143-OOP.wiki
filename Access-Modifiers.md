## Access Modifiers
Access modifiers (aka access specifiers) are keywords used within a struct or a [class](./class) that dictate what other parts of the program can access that particular section of the struct/class. These are also used when determining what level of access a derived class will have to the base class. Access Modifiers come in the form of 3 keywords: 
* `public` 
* `protected`
* `private`

<img src="https://logicmojo.com/assets/dist/new_pages/images/EncapsulationCppAS.png" width="500">

### _Public Keyword_
The `public` keyword dictates that any other part of the program has complete access to that particular section. Any variables or functions residing within this section are accessible to other functions.

### _Protected Keyword_
The `protected` keyword is generally used to ensure only derived classes or the class itself have access to that particular section.

### _Private Keyword_
The `private` keyword stops any and all outside access to that particular section. Any variables or functions residing within this section are accessible **only** to the class itself. The only exception is the [friend keyword](./Friend-Keyword) which can allow certain functions or derived classes to access private members.

### Example
The following showcases what can and cannot be accessed from within and outside the class
```cpp
class A
{
private:
    int x;
protected:
    int y;
public:
    int z;
    int internalFunc() {} // Has access to x, y, and z
};

class B: public A
{
public:
    int inheritFunc() {} // Has access to y and z only
};

int main()
{
    // main and other functions only have access to z
}
```

## Access Modifiers in [Inheritance](./Inheritance)

### _Public Inheritance_
When inheriting using the `public` access modifier, the derived class will keep all access controls the same. That is:
* Public members from the base class stay public when accessed via the derived class
* Protected members from the base class stay protected when accessed via the derived class
* Private members from the base class are still inaccessible via the derived class.

```cpp
class Base
{
public:
    int x;
protected:
    int y;
private:
    int z;
};

class Derived: public Base
{
    // x is public
    // y is protected
    // z is inaccessible from Derived
};
```

### _Protected Inheritance_
When inheriting using the `protected` access modifier, the derived class will only change public members from the base class to protected, that is
* Public members from the base class are now protected when accessed via the derived class
* Protected members from the base class stay protected when accessed via the derived class
* Private members from the base class are still inaccessible via the derived class.

```cpp
class Derived: protected Base
{
    // x is protected
    // y is protected
    // z is inaccessible from Derived
};
```

### _Private Inheritance_
When inheriting using the `private` access modifier, the derived class will change all protections from the base class to private, that is
* Public members from the base class are now inaccessible when accessing the derived class
* Protected members from the base class are now inaccessible when accessing the derived class
* Private members from the base class are still inaccessible via the derived class.

```cpp
class Derived: protected Base
{
    // x is private
    // y is private
    // z is inaccessible from Derived
};
```

### _**Sources:**_
1) https://www.w3schools.com/cpp/cpp_access_specifiers.asp
2) https://www.programiz.com/cpp-programming/public-protected-private-inheritance