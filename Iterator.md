## Iterator
In C++, a variable or other [object](./Object) created solely to help keep track of data that is being traversed or predictably changed, is known as an **iterator**. The C++ Standard Template Library (STL) also includes a built-in iterator for each container that acts similar to a pointer, directing towards a certain element of the container. 

### Example
This example showcases the iterator for `std::vector<int>` by attaching `::iterator` to the end of it.
```cpp
#include <vector>

int main() 
{
    // Creating a vector of integers
    std::vector<int> numbers = {10, 20, 30, 40, 50};

    // Declaring an iterator for the vector
    std::vector<int>::iterator it;

    // Using the iterator to access and print elements of the vector
    std::cout << "Vector elements using iterator:" << std::endl;
    for (it = numbers.begin(); it != numbers.end(); ++it) 
    {
        std::cout << *it << " ";  // Dereferencing the iterator to get the value
    }

    return 0;
}
```
> Code adapted from ChatGPT

The code snippet would successfully traverse the vector and display each element by referencing it through the iterator:
```
Vector elements using iterator:
10 20 30 40 50
```

### Important Notes
* Iterators can be custom made but using the STL iterators for containers has added functionality.


### _**Sources:**_
1) https://www.geeksforgeeks.org/iterators-c-stl/ 