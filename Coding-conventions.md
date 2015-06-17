You should follow these conventions. This page contains only C++ and C# conventions. 

## C++ Conventions

### Classes
All classes should be written with UpperCamelCase. Private members should be placed at the top of the class definition followed by private methods. Protected block follows after private and finally public block. 
```cpp
// classes UpperCamelCase
class UpperCamelCase {
     // private variables at the top
     private:
         // variables lowerCamelCase
         std::string privateVariable;
         // private methods after variables
         void privateMethod();
     protected:
     public:
         // methods lowerCamelCase
         void dummyMethod();
};
```

### Constants and enums
Both follow the same convention which is UpperCamelCase. 
```cpp
// UpperCamelCase
const int Random = 4;
const int AnswerToEverything = 42;

// Enums UpperCamelCase and its fields with UpperCamelCase
enum Enumeration {
     Mornings,
     Everywhere
};
```