This project will be using Doxygen for generating online documentation. You should follow these conventions so the documentation will look homogeneous. You should not use **backlash (\\)** when using [special commands](http://www.stack.nl/~dimitri/doxygen/manual/commands.html), use **@**_command_ instead. 

## In general
The commenting style is close to C# style. Every line should begin with 3 slashes (///). 
```cs
/// @class class
/// @author author
/// Description..
/// ...more stuff..
```

## Classes
Every class should contain: 
* A description what does this class do
* **@class**
* **@author** 

## Methods
Every method should contain:
* A description what does this method do
* **@param** for every parameter there is (if it is not self documenting) 
