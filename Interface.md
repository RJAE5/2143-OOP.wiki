## Interface
A special type of [class](./Class) that is composed entirely of pure virtual methods, that is, where a method has a null function body, is known as an **Interface** (AKA pure abstract). This is opposed to an [abstract class](./Abstract-Class) which has at least one pure virtual function, and at least one defined function. An interface cannot be instantiated directly, but instead is meant to be [inherited](./Inheritance) and it is implied that the derived class(es) will define the functions.

### Exampl
This example outlines using an interface to create two different characters: a `Warrior` and a `Mage`, both inheriting from the `ICharacter` interface.
```cpp
// Interface (Abstract class with pure virtual functions)
class ICharacter {
public:
    virtual void attack() = 0;  // Pure virtual function
    virtual void defend() = 0;  // Pure virtual function
};

// Derived class Warrior implements ICharacter interface
class Warrior : public ICharacter 
{
public:
    void attack() override 
    {
        std::cout << "Warrior attacks with a sword!" << std::endl;
    }

    void defend() override 
    {
        std::cout << "Warrior blocks with a shield!" << std::endl;
    }
};

// Derived class Mage implements ICharacter interface
class Mage : public ICharacter 
{
public:
    void attack() override 
    {
        std::cout << "Mage casts a fireball!" << std::endl;
    }

    void defend() override 
    {
        std::cout << "Mage defends with a magical shield!" << std::endl;
    }
};
```
> Code adapted from ChatGPT

## Important Notes
* Interfaces are the exact opposite of [concrete classes](./Concrete-Class).
* Interfaces are intended to be inherited from, and guarantee any derived class must override every function from the interface.

## _**Sources:**_
1) https://www.tutorialspoint.com/cplusplus/cpp_interfaces.htm
2) https://www.geeksforgeeks.org/cpp-program-to-create-an-interface/