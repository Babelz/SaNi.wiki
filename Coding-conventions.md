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
### Getters and setters
Getters should start with **get** and setters should start with **set**.
```cpp
class Example {
    public:
        //.....
        void setValue(const std::string& value);
        const std::string& getValue() const;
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

### Namespaces
All namespaces should be written with lowercase. 
```cpp
namespace sani {
     namespace math {
     // ....
     }
}
```

### Macros
All macros should be written with UPPERCASE and separated with underscore.
```cpp
// for example
#define SN_CALLBACK_1(target, selector) std::bind(&target, selector, std::placeholders::_1)
#define SN_FORWARD_DECL_1(n, c) namespace n { class c; } }
```

### Type definitions
All type definitions should be written with UpperCamelCase.
```cpp
// for example
typedef std::string String;
typedef std::function<void()> Action;
```

## C# 
### Classes
```cs
```

### Getters and setters
```cs
```

### Constants and enums
Both follow the same convention which is UpperCamelCase. 
```cs
// UpperCamelCase
const int Random = 4;
const int AnswerToEverything = 42;

// Enums UpperCamelCase and its fields with UpperCamelCase
enum Enumeration {
     Mornings,
     Everywhere
}
```

### Namespaces
```cs
```