## Design Patterns
In programming and in OOP alone, there a variety of different ways or "patterns" of coding to achieve something and these different styles are known as **design patterns**. There are upwards of two dozen recognized design patterns which fall into 3 separate categories: Creational, Structural, and Behavioral. This page, however, focuses on the most utilized and essential design patterns that exist within OOP. Each one comes with it's own set of pros and cons, and which design pattern a person uses can either depend on personal preference or the requirements of the program.

## Singleton Pattern
This pattern is centered around having only one instance of a [class](./Class) being instantiated. It is typical that anyone can access this single object from a global point of access, but considering the global access and wanting to limit the number of [objects](./Object) to one, the Singleton design pattern must utilizes a private constructor. To access the private constructor, there may be a public method within the class that has a conditional to create an instance if one does not exist already. This would rely heavily on the [static keyword](./Static-Keyword) for both the variable containing the instance of the class, and the static public method to initialize the class.

### Example
This demonstrates the Singleton design pattern, a creational type, by keeping the constructor and destructors private, the `getInstance()` method is publicly accessible but contains a conditional that will initialize the instance if and only if one does not already exist, otherwise when called, it will return the current instance. Additionally, the copy constructor is deleted to further ensure no additional instances can be created.
```cpp
class Singleton 
{
private:
    // Private constructor to prevent external instantiation
    Singleton()
    {
        std::cout << "Singleton instance created."
                  << std::endl;
    }

    // Private destructor to prevent external deletion
    ~Singleton()
    {
        std::cout << "Singleton instance destroyed."
                  << std::endl;
    }

    // Private static instance variable
    static Singleton* instance;

public:
    // Static method to access the singleton instance
    static Singleton& getInstance()
    {
        // If the instance doesn't exist, create it
        if (!instance) 
            {instance = new Singleton();}
        return *instance;
    }

    // Public method to perform some operation
    void someOperation()
    {
        std::cout
            << "Singleton is performing some operation."
            << std::endl;
    }

    // Delete the copy constructor and assignment operator
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;
};

// Initialize the static instance variable to nullptr
Singleton* Singleton::instance = nullptr;
```
> Code adapted from [GeeksForGeeks](https://www.geeksforgeeks.org/singleton-pattern-c-design-patterns/)





### _**Sources:**_
1) https://www.geeksforgeeks.org/implementation-of-singleton-class-in-cpp/
2) https://refactoring.guru/design-patterns/singleton/cpp/example

## Factory Pattern
The name of the Factory Pattern, a creational type, is derived from the pattern operating similar to a factory. This method makes heavy use of [interfaces](./Interface) and [inheritance](./Inheritance). A typical implementation of the Factory Pattern provides an interface for creating objects but leaves the actual object instantiation to derived classes. This allows for flexibility in object creation and promotes loose coupling between the client code and the concrete products ([GFG](https://www.geeksforgeeks.org/factory-method-pattern-c-design-patterns/)).

### Example
```cpp
// Abstract product class
class Shape 
{
public:
    virtual void draw() = 0;
    virtual ~Shape() {} // Virtual destructor for polymorphism
};

// Concrete product class - Circle
class Circle : public Shape 
{
public:
    void draw() override 
    {
        std::cout<<"Drawing a Circle"<< std::endl;
    }
};

// Concrete product class - Square
class Square : public Shape 
{
public:
    void draw() override 
    {
        std::cout<<"Drawing a Square"<<std::endl;
    }
};

// Abstract creator class
class ShapeFactory 
{
public:
    virtual Shape* createShape() = 0;
    virtual ~ShapeFactory() {} // Virtual destructor for polymorphism
};

// Concrete creator class - CircleFactory
class CircleFactory : public ShapeFactory 
{
public:
    Shape* createShape() override 
    {
        return new Circle();
    }
};

// Concrete creator class - SquareFactory
class SquareFactory : public ShapeFactory 
{
public:
    Shape* createShape() override 
    {
        return new Square();
    }
};

int main() 
{
    ShapeFactory* circleFactory = new CircleFactory();
    ShapeFactory* squareFactory = new SquareFactory();

    Shape* circle = circleFactory->createShape();
    Shape* square = squareFactory->createShape();

    circle->draw(); // Output: Drawing a Circle
    square->draw(); // Output: Drawing a Square

    delete circleFactory;
    delete squareFactory;
    delete circle;
    delete square;

    return 0;
}
```
> Code adapted from [GeeksForGeeks](https://www.geeksforgeeks.org/factory-method-pattern-c-design-patterns/)

### _**Sources:**_
1) https://www.geeksforgeeks.org/factory-method-pattern-c-design-patterns/
2) https://refactoring.guru/design-patterns/factory-method/cpp/example

## Observer Method
The Observer Pattern, a behavioral design pattern, that defines a one-to-many dependency between objects, meaning that when one object (the subject) changes its state, all its dependents (observers) are notified and updated automatically. 

### Example
```cpp
// Observer interface
class Observer 
{
public:
    virtual void update(float temperature, float humidity, float pressure) = 0;
};

// Subject (WeatherStation) class
class WeatherStation 
{
private:
    float temperature;
    float humidity;
    float pressure;
    std::vector<Observer*> observers;

public:
    void registerObserver(Observer* observer) 
    {
        observers.push_back(observer);
    }

    void removeObserver(Observer* observer) 
    {
        // You can implement the removal logic if needed.
    }

    void notifyObservers() 
    {
        for (Observer* observer : observers) 
        {
            observer->update(temperature, humidity, pressure);
        }
    }

    void setMeasurements(float temp, float hum, float press) 
    {
        temperature = temp;
        humidity = hum;
        pressure = press;
        notifyObservers();
    }
};

// Concrete Observer
class Display : public Observer 
{
public:
    void update(float temperature, float humidity, float pressure) {
        std::cout << "Display: Temperature = " << temperature
                  << "°C, Humidity = " << humidity
                  << "%, Pressure = " << pressure << " hPa"
                  << std::endl;
    }
};

int main() 
{
    WeatherStation weatherStation;

    // Create displays
    Display display1;
    Display display2;

    // Register displays as observers
    weatherStation.registerObserver(&display1);
    weatherStation.registerObserver(&display2);

    // Simulate weather data updates
    weatherStation.setMeasurements(25.5, 60, 1013.2);
    weatherStation.setMeasurements(24.8, 58, 1014.5);

    return 0;
}
```
> Code adapted from [GeeksForGeeks](https://www.geeksforgeeks.org/observer-pattern-c-design-patterns/)

## _**Sources:**_
1) https://www.geeksforgeeks.org/observer-pattern-c-design-patterns/
2) https://refactoring.guru/design-patterns/observer/cpp/example

## Other Design Patterns
While the differences become minimal with the more design patterns that are described, the following are the remaining design patterns within their respective category that were not defined within this page

|     Creational     |     Structural     |     Behavioral         |
| ------------------ | ------------------ | ---------------------- |
| Abstract Factory   | Adapter            | Template Method        |
| Builder            | Composite          | Mediator               |
| Prototype          | Proxy              | Chain of Responsibility|
|                    | Fly Weight         | Strategy               |
|                    | Facade             | Command                |
|                    | Bridge             | State                  |
|                    | Decorator          | Visitor                |
|                    |                    | Iterator               |
|                    |                    | Interpreter            |
|                    |                    | Memento                |
