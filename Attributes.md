## Attributes

One of the main points of [encapsulation](./Encapsulation) is bundling different types of items together into one container. These different types of items are known as **attributes** (AKA Member Variables) when using a [class](./Class) to accomplish encapsulation. Attributes can range from primitive types to other abstract data types (ADT). Each [object](./Object) has their own set of attributes which they manage known as [instance variables](./Instance-Variable), unless the attribute was declared using the [static keyword](./Static-Keyword), in which case the attribute is a single value shared and managed by all instances, known as a [class variable](./Class-Variable).

### Example
```cpp
class A
{
private:
    // Attributes go here
    int w;
    float x;
    double y;
    char z;

public:
    // Methods go here
};
```

### Important Notes
* Attributes are typically located in the `private` [access area](./Access-Modifiers) of a class so they cannot be used/manipulated outside of the class.
     * This is contrary to [methods](./Method) which are generally how a user will interact with an object, so they should be in the `public` portion.
* Typically, each object has its own copy of attributes, known as instance variables, which the object will manage and manipulate for only itself.

### _**Sources:**_
1) https://www.ibm.com/docs/en/spss-modeler/saas?topic=programming-defining-class-attributes-methods
2) https://www.w3schools.com/cpp/cpp_classes.asp
