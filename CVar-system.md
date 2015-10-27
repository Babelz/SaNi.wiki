Contains information about the cvar system of the engine.

# Table of contents
* [Files][files]
* [Types][types]
* [Variables][variables]
* [Comments][comments]
* [Keywords][keywords]
* [Require][require]
* [Message][message]
* [Include][include]
* [Volatile][volatile]
* [Compiler error handling][compiler error handling]
* [Compilation steps][compilation steps]

[files]: https://github.com/Babelz/SaNi/wiki/CVar-system#files
[types]: https://github.com/Babelz/SaNi/wiki/CVar-system#types
[variables]: https://github.com/Babelz/SaNi/wiki/CVar-system#variables
[comments]: https://github.com/Babelz/SaNi/wiki/CVar-system#comments
[keywords]: https://github.com/Babelz/SaNi/wiki/CVar-system#keywords
[require]: https://github.com/Babelz/SaNi/wiki/CVar-system#require
[message]: https://github.com/Babelz/SaNi/wiki/CVar-system#message
[include]:https://github.com/Babelz/SaNi/wiki/CVar-system#include
[compilation steps]:https://github.com/Babelz/SaNi/wiki/CVar-system#compilation-steps
[volatile]:https://github.com/Babelz/SaNi/wiki/CVar-system#volatile
[compiler error handling]: https://github.com/Babelz/SaNi/wiki/CVar-system#compiler-error-handling

## Files
When the engine is started, the cvar system starts to look for *.cfg files inside
the engines "configuration" folder, this folder is located in the root of the engine.
User can create folder inside the configuration folder and put .cfg files inside them, 
the system will find them with no problems. 

The engine will look for main.cfg first, that contains the engines startup configuration.
If the main.cfg is not found, a default configuration will be loaded. After this user
can start loading hes own files trough the game console.

## Types
The configuration system supports the following types:
* Strings
* 32-bit integers
* 32-bit floating point numbers
* 64-bit floating point numbers

Variables surrounded by quotes are handled as strings.
Variables with only numbers in them are handled as integers or bools.
Variables with numbers with ending with "f" are handled as 32-bit floating point numbers.
Variables with numbers with them and a decimal part with no "f" ending are handled as 64-bit floating point numbers.

## Variables
Variables can be declared with given syntax:
```cpp
[var_name] value
```

You can declare variables inside configuration files as follows:
```cpp
my_custom_var 10
```

Redeclaration of a variable will emit an error.

Following rules apply for variable declarations:
* Names can't contain white space
* Second declaration of same variable will override the old value
* Types are resolved from the value
* Value must be assigned to variable when declaring
* Name can't be a keyword

## Comments
For commenting your configuration, you can use C-style single line comments.
Example comment:
```cpp
// Example comment.
my_string_var "str"
my_int_var    10
my_32_fp      32.0f  // Another comment.
```

## Keywords
The configuration language supports two few keywords. These are:
* require
* message
* include
* volatile

## Require
Require keyword is used to give variables a set of rules. These rules are basic conditionals.
Declarations surrounded by a require block can't be modified unless the condition returns true.
User can chain many conditionals using the and (&&) operator and the or (||) operators.

Require can understand the following conditionals:
* < 
* >
* <=
* >=
* ==
* !=

If the require only contains a variable name, the variable will be handled as a bool.

Example uses of require:
```cpp
my_var 10

// Handled as a bool. Returns true.
require (my_var)
    // User can access this as my_var != 0.
    my_bool_locked_var 128
require

require (my_var < 10) 
   // Re-declaration of my_var during the "compilation" time.
   // This causes an error as redeclarations are not allowed.
   my_var 11
require

require (my_var == 11) 
   my_locked_var "I can't be modified until my_var equals 11!"
require
```

At the current state of the system, require statements only work with one operator. Support for multiple 
operators will be added in the future. The system itself already has support for this feature, but the 
validation process is missing.

## Message
Message keyword can be used at the very start of any require block. If a cvar in this given block is being locked by a requirement statement, this message will be shown to the user.

```cpp
require (sv_cheats)
   message(Requires sv_cheats 1)
require
```

No string quotes are needed. Everything inside the parenthesis will be treated as a string. 

## Include
Links a file to the calling file. Causes all the files contents to be copied to the 
including file. Files can't be included inside require blocks.

```cpp
include myvars.cfg // Causes myvars.cfg to be copied to this file.
```

## Volatile
The volatile keyword can be applied to variable declarations. This keyword causes the variables
state to be synced with the file it was loaded from when the system is being shut down.

For example:
```cpp
volatile a 10 // Synced variable.
b 10          // Not synced variable.
```

Now let's say that the variable "a" gets changed to 20 at run time and variable "b" gets changed to 20,
the system will sync all volatile variables to the file and the file would look like this: 
```cpp
volatile a 20 // Synced variable.
b 10          // Not synced variable.
```

## Compiler error handling
The compiler has 3 layers where it looks for errors. The tokenizer looks for major syntax errors, while the parser looks for more minor syntax errors. The compiler is responsible of keeping track of the current require scope level. If the scope level at the end of compilation is not zero (lowest most scope level), this will emit and error.

## Compilation steps
The compilation steps of a file are pretty simple and straightforward.

First, the wanted file will loaded from the configuration folder.
After this step, the linker will link all the files included in this file.
After linkage, the file will be tokenized by the tokenizer. 

After these processes the compiler will start compiling the tokens thus trying to emit given conditions and cvars.