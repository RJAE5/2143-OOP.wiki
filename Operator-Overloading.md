## Operator Overloading
Operator overloading in C++ allows you to define custom behavior for operators (like `+`, `-`, etc.) when they are applied to [objects](./Object) of user-defined types ([classes](./Class)). This enables objects to be used with operators in a natural way, just like built-in types. For example, you can overload the `+` operator to add two objects (i.e. fractions with numerators and denominators) together or overload the `<<` operator to print an object. Overloading enhances code readability and allows more intuitive interaction with complex objects.

### Example
In this example, the `+` operator is overloaded to add two `Point` objects, and the `<<` operator is overloaded to print a `Point` object.
```cpp
class Point 
{
public:
    int x, y;

    Point(int a, int b) : x(a), y(b) {}

    // Overload + operator to add two Points
    Point operator+(const Point& p) 
    {
        return Point(x + p.x, y + p.y);
    }

    // Overload << operator for printing the Point
    friend ostream& operator<<(ostream& os, const Point& p) 
    {
        os << "(" << p.x << ", " << p.y << ")";
        return os;
    }
};

int main() {
    Point p1(1, 2), p2(3, 4);
    Point p3 = p1 + p2;  // Using overloaded + operator
    cout << p3 << endl;   // Using overloaded << operator
    return 0;
}
```
> Code adapted from ChatGPT

### Important Notes
* Operator overloading allows the normal operators (`+`,`-`, etc.) to be used with custom user-defined types
* Choosing to overload an operator improves readability and intuitiveness 

### _**Sources:**_
1) https://www.geeksforgeeks.org/operator-overloading-cpp/
2) https://learn.microsoft.com/en-us/cpp/cpp/operator-overloading?view=msvc-170