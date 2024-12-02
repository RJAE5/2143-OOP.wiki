## Abstraction
Abstraction is the concept of hiding all unnecessary items and making the surface of a program extremely readable. The most obvious use case is within OOP where users will interact with only the surface level of a program or [class](./Class) while any background work is not shown to the user. This comes in two generalized forms:

* Data Abstraction
> Displaying only necessary data to the user while hiding unnecessary items
* Process Abstraction
> Hiding internal implementation of [methods](./Method) while not disclosing any unnecessary work to the user 

### Example
In this class representing a vehicle, abstraction is used via hiding the unnecessary items from the owner, who does not really need to know the piston count or the factory where the vehicle was assembled. However, the owner most definitely should know things such as the company, model, and color of their car.
```cpp
class Vehicle
{
private:
     void piston()
     {std::cout << "4 piston\n";}

      void factoryWhoMade()
      {std::cout << "OKC Assembly\n";}
public:
      void company()
      {std::cout << "Ford\n"}

      void model()
      {std::cout << "SIMPLE\n";}

      void color()
      {std::cout << "Red\n";}
};
```
> Code adapted from [geeksforgeeks.org](https://www.geeksforgeeks.org/abstraction-in-cpp/)

### Important Notes
Abstraction helps the user avoid writing the low-level code, avoids duplicate and redundant code, helps increase security of an application, and reduces complexity.

### _**Sources:**_
1) https://pwskills.com/blog/what-is-abstraction-in-oops-definition-types-and-advantages/
2) https://www.geeksforgeeks.org/abstraction-in-cpp/