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