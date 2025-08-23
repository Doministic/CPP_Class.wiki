***
# Week 1 - Class 1: Variables and Char

## Variables:
A variable is the defining block of how we read data. 
These are pieces of a puzzle that we create to order data in a readable way to translate binary to a human readable language. 

## Why This Matters
In Python, creating a variable is as simple as writing x = 5. You don't tell Python what type x is; it figures it out at runtime.
Later, you can even reassign x = 'hello' and Python will happily accept it.
C++ is very different. In C++, variables have a fixed type that is chosen at compile time and can never change. That type
controls how much memory is reserved, what operations are legal, and how the compiler translates your code into
machine instructions.
To see this difference clearly, we will start with the simplest C++ type: the char.

### What Is a Variable in C++?
Think of a variable as an empty box. The programming language we use will tell us what we can do to and how we can manipulate said box.

Some programming languages let us change the box how we see fit, we can make the box into a start and then later change it back into a box. 
Other programming languages, once we say this is a box, it is set in stone - and after we build or "create" the object we are stuck with a box. 

### Programming language examples:
* In Python: a variable is more like a sticky note where we just have an address of the box. When we want to change what the variable is looking at, we just change the address.
  * Lets say we have some variable **x**. **x** is more like a sticky note with the address of a house on it. The 'house' is the object that **x** is telling us to go to. 
* In C++: a variable is the box. When we say we want the variable to be a box - later we cannot tell that box it will be something else. We will build the box, and then we are stuck with the box.
  * C++: Lets use the variable **x** again. **x** is the house itself, where the layout of the house is decided when we build it. Once built, the house cannot change.

***

## The char Type
* char is the smallest integer type in C++.
* It always has size 1 byte.
* CHAR_BIT defines how many bits in a byte (usually 8).
* Typically char stores 8 bits -> 256 possible values.
* Signed char range: -128...127. Unsigned char range: 0...255.

Which one you get depends on your compiler.
### Declaring and Initializing char
C++ offers several initialization (init) styles:
```cpp
char c1 = 'A'; // copy init
char c2('B'); // direct init
char c3{'C'}; // brace init (preferred)
```

Always initialize variables. Uninitialized variables contain "garbage".
## Example Program
```cpp
#include <iostream>

int main() {
   char c1 = 'A'; // copy initialization (C Standard initialization)
   char c2('B');  // direct initialization (CPP intitializaiton)
   char c3{'C'}; // list initialization (Initialization in CPP starting from C++11)

   std::cout << "sizeof(char) = " << sizeof(char) << " byte(s)\n";
   std::cout << "CHAR_BIT = " << CHAR_BIT << " bits per byte\n";
   std::cout << "c1 = " << c1 << " c2 = " << c2 << << " c3 = " << c3 "\n";
}
```

## Sample Output
```
sizeof(char) = 1 byte(s)
CHAR_BIT = 8 bits per byte
c1 = A c2 = B c3 = C
```
***

### ASCII Table (Partial)
| Char  |     Code      |
|:-----:|:-------------:|
|  'A'  |       65      |
|  'B'  |       66      | 
|  'C'  |       67      |
|  'a'  |       97      |
|  'b'  |       98      |
|  'c'  |       99      |
|  '0'  |       48      |
|  '1'  |       49      |
|  ' '  |       32      |

[Official ASCII Chart](https://www.ascii-code.com/)

### Memory Output
```cpp
Variable: char c1 = 'A';
```

| Byte Size |  Bit Size |  Binary   |     HEX     |    Symbol    |     Code    |
|:---------:|:---------:|:---------:|:-----------:|:------------:|:-----------:|
|   1 Byte  |   8 Bits  |  01000001 |      41     |      'A'     |      65     |

>[!WARNING] 
> ## Common Mistakes
> 1. Thinking char is only for text. It's just a tiny integer.
> 1. Forgetting signedness. (char)200 may print as -56.
> 1. Using uninitialized variables leads to undefined behavior.

## Exercises
1. Write a program that prints ASCII codes of 'A','B','C'.
1. Test whether char is signed or unsigned on your compiler.
1. Print CHAR_BIT.
1. Loop from 65 to 90 and print characters.
1. Project Tie-In




Downloadable PDF: [cpp14_student_class1.pdf](https://github.com/user-attachments/files/21867751/cpp14_student_class1.pdf)