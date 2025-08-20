***
# Week 1 - Class 1: Variables and Char
## Why This Matters
In Python, creating a variable is as simple as writing x = 5. You don't tell Python what type x is; it figures it out at runtime.
Later, you can even reassign x = 'hello' and Python will happily accept it.
C++ is very different. In C++, variables have a fixed type that is chosen at compile time and can never change. That type
controls how much memory is reserved, what operations are legal, and how the compiler translates your code into
machine instructions.
To see this difference clearly, we will start with the simplest C++ type: the char.

### What Is a Variable in C++?
Think of a variable as a box in memory.
* In Python: the box only stores a reference to an object.
* In C++: the box stores the actual value (unless you explicitly use pointers or references).

### Analogy:
* Python: x is like a sticky note with the address of a house on it. The 'house' is the object.

* C++: x is the house itself. Its layout is decided at compile time and cannot change.
***
### Bit Conversion Explanation: 
 * Every bit in a byte starts counting from right to left. 
 * Since bits are a binary expression - each bit is a power of 2 starting at 0
 ** Each bit in an 8 bit expression is either a 1 (on or active) or 0 (off or inactive)
 * Every bit to the left increases the value by another factor of 2
 ** a 2 bit value could be 11, 10, 01, or 00; in decimal that is 3, 2, 1 or 0
 ** a 3 bit value could be 111, 110, 101, 100, 011, 010, 001, or 000; 7, 6, 5, 4, 3, 2, 1, or 0. 
 ** by increasing the number of bits be effectively increase the potential 

Using an 8 bit binary expression (equivalent to 1 byte of data) we will go through the binary transformation to decimal:
```binary
Value 255 in Binary = 1 1 1 1 1 1 1 1
```
Every binary term can be translated to a decimal using $(2^n) - 1$; we subtract 1 at the end because we start counting at 0

8 bits all set to 1 would then be equated as such: $(2^8) - 1 = 255$; Another way of looking at this would be to do the following: 
$sum_{k=0}^n-1 2^k$
<details>
<summary>Graph showing conversion of the Binary: "11111111" to Decimal: "255".</summary> 

```mermaid
   graph TD;
   title@{ shape: circle, label: "8 Bit Binary Conversion:"} --> Binary[1 1 1 1 1 1 1];
    Binary --> A@{ shape: lean-r, label: "1"} --> I{2^7} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> R[1 * 2^7 = 128] -->|\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "128 + 64 + 32 + 16 <br> + 8 + 4 + 2 + 1"} --> |=| Total@{ shape: dbl-circ, label: "255"};
    Binary --> B@{ shape: lean-r, label: "1"} --> J{2^6} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> S[1 * 2^6 = 64] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "128 + 64 + 32 + 16 <br> + 8 + 4 + 2 + 1"} --> |=| Total@{ shape: dbl-circ, label: "255"};
    Binary --> C@{ shape: lean-r, label: "1"} --> K{2^5} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> T[1 * 2^5 = 32] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "128 + 64 + 32 + 16 <br> + 8 + 4 + 2 + 1"} --> |=| Total@{ shape: dbl-circ, label: "255"}; 
    Binary --> D@{ shape: lean-r, label: "1"} --> L{2^4} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> U[1 * 2^4 = 16] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "128 + 64 + 32 + 16 <br> + 8 + 4 + 2 + 1"} --> |=| Total@{ shape: dbl-circ, label: "255"};
    Binary --> E@{ shape: lean-r, label: "1"} --> M{2^3} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> V[1 * 2^3 = 8] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "128 + 64 + 32 + 16 <br> + 8 + 4 + 2 + 1"} --> |=| Total@{ shape: dbl-circ, label: "255"}; 
    Binary --> F@{ shape: lean-r, label: "1"} --> N{2^2} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> W[1 * 2^2 = 4] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "128 + 64 + 32 + 16 <br> + 8 + 4 + 2 + 1"} --> |=| Total@{ shape: dbl-circ, label: "255"}; 
    Binary --> G@{ shape: lean-r, label: "1"} --> O{2^1} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> X[1 * 2^1 = 2] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "128 + 64 + 32 + 16 <br> + 8 + 4 + 2 + 1"} --> |=| Total@{ shape: dbl-circ, label: "255"}; 
    Binary --> H@{ shape: lean-r, label: "1"} --> P{2^0} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> Y[1 * 2^0 = 1] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "128 + 64 + 32 + 16 <br> + 8 + 4 + 2 + 1"} --> |=| Total@{ shape: dbl-circ, label: "255"}; 
```
</details>

8 bits set as 01101100 would then be equated as such: $(2^8) - (2^7 + 2^4 + 2^1 + 2^0) - 1 = (2^6 + 2^5 + 2^3 + 2^2) = 108$;
Another way of looking at this would be to do the following: 

<details>
<summary>Graph showing conversion of the Binary: "01101100" to Decimal: "108".</summary> 

```mermaid
   graph TD;
   title@{ shape: circle, label: "8 Bit Binary Conversion:"} --> Binary[0 1 1 0 1 1 0 0];
    Binary --> A@{ shape: lean-r, label: "0"} --> I{2^7} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> R[0 * 2^7 = 128] -->|\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "64 + 32 + 8 + 4"} --> |=| Total@{ shape: dbl-circ, label: "108"};
    Binary --> B@{ shape: lean-r, label: "1"} --> J{2^6} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> S[1 * 2^6 = 64] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "64 + 32 + 8 + 4"} --> |=| Total@{ shape: dbl-circ, label: "108"};
    Binary --> C@{ shape: lean-r, label: "1"} --> K{2^5} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> T[1 * 2^5 = 32] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "64 + 32 + 8 + 4"} --> |=| Total@{ shape: dbl-circ, label: "108"}; 
    Binary --> D@{ shape: lean-r, label: "0"} --> L{2^4} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> U[0 * 2^4 = 16] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "64 + 32 + 8 + 4"} --> |=| Total@{ shape: dbl-circ, label: "108"};
    Binary --> E@{ shape: lean-r, label: "1"} --> M{2^3} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> V[1 * 2^3 = 8] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "64 + 32 + 8 + 4"} --> |=| Total@{ shape: dbl-circ, label: "108"}; 
    Binary --> F@{ shape: lean-r, label: "1"} --> N{2^2} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> W[1 * 2^2 = 4] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "64 + 32 + 8 + 4"} --> |=| Total@{ shape: dbl-circ, label: "108"}; 
    Binary --> G@{ shape: lean-r, label: "0"} --> O{2^1} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> X[0 * 2^1 = 2] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "64 + 32 + 8 + 4"} --> |=| Total@{ shape: dbl-circ, label: "108"}; 
    Binary --> H@{ shape: lean-r, label: "0"} --> P{2^0} -->|Multiply by| Q@{ shape: lean-l, label: "Bit Value (0 or 1)"} --> Y[0 * 2^0 = 1] --> |\+| Z@{ shape: braces, label: "Sum of each bit:"} --> sum@{ shape: processes, label: "64 + 32 + 8 + 4"} --> |=| Total@{ shape: dbl-circ, label: "108"}; 
```
</details>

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
#include <climits>
using namespace std;
int main() {
char c1 = 'A';
char c2{'B'};
cout << "sizeof(char) = " << sizeof(char) << " byte(s)\n";
cout << "CHAR_BIT = " << CHAR_BIT << " bits per byte\n";
cout << "c1 = " << c1 << " c2 = " << c2 << "\n";
int code = (int)c1;
cout << "ASCII of c1 = " << code << "\n";
}
```

## Sample Output
```
sizeof(char) = 1 byte(s)
CHAR_BIT = 8 bits per byte
c1 = A c2 = B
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