## SOLID Principles
The **SOLID Principles** are a set of five [object-oriented design principles](Object-Oriented-Design-Principles) that help create more maintainable, flexible, and scalable object-oriented software. These principles aim to improve the structure and design of code to make it easier to extend and modify without breaking existing functionality.

## Single Responsibility Principle (SRP)
* **Definition:** A [class](./Class) should have only one reason to change, meaning it should have only one job or responsibility. Every class should be responsible for a single part of the functionality provided by the software.
* **Purpose:** Reduces the complexity of a class and makes it easier to maintain.
* **Example:** A `User` class should handle only user-related operations like storing user data, not handle operations related to user authentication or logging.

### Example
```cpp
class User 
{
public:
    void saveUserData() { /* Save user data to the database */ }
};
```

## Open/Closed Principle (OCP)
* **Definition:** Software entities (classes, modules, functions, etc.) should be open for extension but closed for modification. This means that you should be able to add new functionality without altering existing code.
* **Purpose:** Promotes the use of [polymorphism](./Polymorphism), [inheritance](./Inheritance), and [interfaces](./Interface), allowing the system to be extended without modifying existing working code.
* **Example:** If you want to add new types of notifications (e.g., email, SMS), you can create new classes that extend a `Notification` class instead of modifying the `Notification` class itself.

### Example
```cpp
class Notification 
{
public:
    virtual void send() = 0;
};

class EmailNotification : public Notification 
{
public:
    void send() override {std::cout << "Sending email..." << std::endl;}
};

class SMSNotification : public Notification 
{
public:
    void send() override {std::cout << "Sending SMS..." << std::endl; }
};
```

## Liskov Substitution Principle (LSP)
* **Definition:** Objects of a derived class should be able to replace objects of the base class without affecting the correctness of the program. In other words, a subclass should extend the behavior of a parent class without changing its expected behavior.
* **Purpose:** Ensures that derived classes can be used interchangeably with their base class, preserving the integrity of the code.
* **Example:** A `Square` class should not override methods in a `Rectangle` class in such a way that it breaks the behavior of Rectangle.

### Example
```cpp
class Rectangle 
{
public:
    virtual void setWidth(int w) {width = w;}
    virtual void setHeight(int h) {height = h;}
protected:
    int width, height;
};

class Square : public Rectangle 
{
public:
    void setWidth(int w) override 
    {
        width = height = w;  // A square has equal width and height
    }
    void setHeight(int h) override 
    {
        width = height = h;  // A square has equal height and width
    }
};
```

## Interface Segregation Principle (ISP)
* **Definition:** A client should not be forced to implement interfaces it doesn’t use. This principle advocates for creating smaller, more specific interfaces rather than large, general-purpose ones.
* **Purpose:** Helps avoid making classes depend on methods they do not need or use, leading to cleaner and more maintainable code.
* **Example:** Instead of having a single `Machine` interface that includes all kinds of methods (like `print()`, `scan()`, `fax()`), you can split them into multiple smaller interfaces such as `Printer`, `Scanner`, etc.

### Example
```cpp
class Printer 
{
public:
    virtual void print() = 0;
};

class Scanner 
{
public:
    virtual void scan() = 0;
};

class MultiFunctionPrinter : public Printer, public Scanner 
{
public:
    void print() override { std::cout << "Printing..." << std::endl;}
    void scan() override { std::cout << "Scanning..." << std::endl;}
};
```

## Dependency Inversion Principle (DIP)
* **Definition:** High-level modules should not depend on low-level modules. Both should depend on abstractions (e.g., interfaces or abstract classes). Also, abstractions should not depend on details; details should depend on abstractions.
* **Purpose:** This principle reduces coupling between high-level logic and low-level implementation details, making the code more flexible and easier to maintain.
* **Example:** Instead of a `PaymentProcessor` class directly using a `CreditCard` class, you can define an [abstraction](./Abstraction) (e.g., `PaymentMethod` interface) that both `CreditCard` and `PayPal` implement, and the `PaymentProcessor` will depend on this interface.

### Example
```cpp
class PaymentMethod 
{
public:
    virtual void pay() = 0;
};

class CreditCard : public PaymentMethod 
{
public:
    void pay() override {std::cout << "Paying with Credit Card..." << std::endl;}
};

class PayPal : public PaymentMethod 
{
public:
    void pay() override {std::cout << "Paying with PayPal..." << std::endl;}
};

class PaymentProcessor 
{
private:
    PaymentMethod* paymentMethod;
public:
    PaymentProcessor(PaymentMethod* method) : paymentMethod(method) {}
    void processPayment() 
    {
        paymentMethod->pay();
    }
};
```

### Important Notes
* Using SOLID principles allows developers to create code this is more modular, scalable, maintainable, and readable

### _**Sources:**_
1) [ChatGPT](chat.openai.com)
2) https://www.digitalocean.com/community/conceptual-articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design
3) https://www.geeksforgeeks.org/solid-principle-in-programming-understand-with-real-life-examples/