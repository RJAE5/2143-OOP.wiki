## Inheritance
In OOP, a beneficial capability of classes is the ability to **inherit** from other classes. Simply, new classes inheriting from existing classes carry over the [methods](./Method) and [attributes](./Attributes) from the existing class. This cuts down on repeated code and allows broader, more abstract classes to be made which will be further defined and implemented down the inheritance chain. Inheritance also allows the possibility of [abstract classes](./Abstract-Classes) and [interfaces](./Interface).

There are numerous terms when describing the inherited-from class and the inherited-to class. A short list can be found below, but the terms can be used interchangeably in the world of OOP.

| Inherit From | Inherit To|
| ------------ | --------- |
| Base         | Derived   |
| Parent       | Child     |
| Super        | Sub       |

### Inheritance vs. Composition
Inheritance is one of two main OOP concepts to be utilized when classes start requiring more than just the primitive types. Inheritance, as opposed to [composition](./Composition), is used when the relationship between two classes can be read as "IS-A". For example: "A laptop IS-A computer." More technically, class `Laptop` would inherit from class `Computer`.

## Types of Inheritance 
There exists several structures of inheritance in OOP which can be used to accomplish different tasks:
* Single: One base class ------------> one derived class
* Multiple: Multiple base classes ---> one derived class
* Hierarchical: One base class ------> multiple derived classes
* Multilevel: One base class --------> one derived class to another derived class

Additionally, there are two more complex types of inheritance:
* Hybrid: Any combination of the above types
* Multipath: One base class can travel directly to a certain derived class or indirectly through other derived classes

More simply illustrated:

<img src="https://www.careerride.com/images/Solved-Paper/different-types-of-inheritance.png" size="300">

## Inheritance Permissions
When inheriting, an [access modifier](./Access-Modifiers) must be used to determine what level of protection to inherit. For a detailed breakdown on how permission inherit, see [**Access Modifiers**](./Access-Modifiers).

## Simple Inheritance Example
This example is generic as simple inheritance is seldom used and has limited functionality
```cpp
class A
{
protected:
    int x; // x must be protected, other derived classes would not have access

public:
    A() x(0) {}
    int getx() {return x;}
};

class B : public A
{
    char y; // Only one character variable, no integer

public:
    B() 
    {
        x = 1; // B has access to x because of inheritance
        y = 'A';
    }

    char gety() {return y;}
};

int main()
{
    A a;
    B b;

    std::cout << "a's x: " << a.getx() << std::endl;
    // std::cout << "a's y: " << a.gety() << std::end; // This would error because A never got a `gety()` function
    std::cout << "b's x: " << b.getx() << std::endl; // B does not have `getx()` directly, but it can use the function via inheritance
    std::cout << "b's y: " << b.gety() << std::endl;

    return 0;
}
```
The code snippet would output the following:
```
a's x: 0
b's x: 1
b's y: A
```

### Hierarchical Inheritance
The following example depicts video game character classes utilizing hierarchical inheritance as it is an intuitive example of this type of inheritance
```cpp
// Base class
class Character 
{
public:
    std::string name;
    
    Character(std::string characterName) : name(characterName) {}

    void introduce() 
    {
        std::cout << "I am " << name << ", a video game character!" << std::endl;
    }
};

// Derived class Warrior
class Warrior : public Character 
{
public:
    Warrior(std::string characterName) : Character(characterName) {}

    void attack() 
    {
        std::cout << name << " attacks with a sword!" << std::endl;
    }

    void defend() 
    {
        std::cout << name << " defends with a shield!" << std::endl;
    }
};

// Derived class Mage
class Mage : public Character 
{
public:
    Mage(std::string characterName) : Character(characterName) {}

    void castSpell() 
    {
        std::cout << name << " casts a fireball!" << std::endl;
    }

    void teleport() 
    {
        std::cout << name << " teleports to a distant location!" << std::endl;
    }
};

int main() 
{
    Warrior warrior("Arthur");
    Mage mage("Merlin");

    // Warrior's actions
    warrior.introduce();
    warrior.attack();
    warrior.defend();

    // Mage's actions
    mage.introduce();
    mage.castSpell();
    mage.teleport();

    return 0;
}
```
> Code adapted from ChatGPT

The code snippet would output the following:
```
I am Arthur, a video game character!
Arthur attacks with a sword!
Arthur defends with a shield!
I am Merlin, a video game character!
Merlin casts a fireball!
Merlin teleports to a distant location!
```

## Important Notes
* Inheritance carries over protected and public attributes/methods depending on the access specifier used when inheriting.
* Inheritance should be read as "IS-A" as opposed to composition.
* The numerous types of inheritance allow multiple ways of structuring class hierarchies.

### _**Sources:**_
1) https://www.geeksforgeeks.org/inheritance-in-c/
2) https://www.w3schools.com/cpp/cpp_inheritance.asp