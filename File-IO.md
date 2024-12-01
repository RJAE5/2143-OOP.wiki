## File I/O
Input and output from an external file is simply known as **File I/O**. Typically accomplished through the `<fstream>` library in C++. This library includes two streams: `ifstream` and `ofstream` for input and output respectively. These stream can accomplish both reading in from a file and printing data to a file. Additionally, file streams can be encapsulated in classes, further organizing code and enabling simpler reuse.

### Example
```cpp
#include <iostream>
#include <fstream>  // For file I/O
#include <string>

int main() 
{
    // Writing to a file
    std::ofstream outFile("example.txt");  // Open the file for writing
    if (outFile.is_open()) 
    {
        outFile << "Hello, World!\n";
        outFile << "This is a simple file I/O example in C++.\n";
        outFile.close();  // Close the file after writing
    } 
    else 
        std::cout << "Error opening file for writing." << std::endl;

    // Reading from a file
    std::ifstream inFile("example.txt");  // Open the file for reading
    std::string line;
    if (inFile.is_open()) 
    {
        while (getline(inFile, line)) 
        {
            std::cout << line << std::endl;  // Print each line from the file
        }
        inFile.close();  // Close the file after reading
    } 
    else 
        std::cout << "Error opening file for reading." << std::endl;

    return 0;
}
```
> Code adapted from ChatGPT

Assuming successful opening of the `example.txt` file, the outputs of the code would be the following:
> `example.txt`
```
Hello, world!
This is a simple file I/O example in C++.
```
> console
```
Hello, world!
This is a simple file I/O example in C++.
```

### Important Notes
* File I/O can be extremely useful as to not require all data to be input to the program manually.
* Careful consideration must be taken when opening files as a slight typo could stop the program from working entirely.

### _**Sources:**_
1) https://cplusplus.com/doc/tutorial/files/