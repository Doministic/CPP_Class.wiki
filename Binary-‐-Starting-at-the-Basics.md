# Binary - The most Fundamental Building Block of Computers and Programming. 

***

## Binary: Definition and Expalnation:
**Binary is defined as a numerical system of base 2.**

In school we learn how to count using the base 10 system - also called Decimal. 

These systems are all prefixed with the base they use (usually in terms using latin or greek prefixes) -

> i.e. **BI**nary (Base 2), **DEC**imal (Base 10), **HEXADEC**imal (base 16), **TRI**nary (base 3), **DUODEC**imal (base 12), etc.

Computers can only read in Binary, base 2 which is 1's and 0's. 

Humans have a hard time reading and understanding larger groups of 1's and 0's. 

Would you be able to tell me what this means just by looking at it?  
> *01001000 01100101 01101100 01101100 01101111 00100000 01010111 01101111 01110010 01101100 01100100*

hint try thinking in terms of binary using ASCII
  
Now if you were a computer you would recognize when translated using ASCII as:  
<details><summary>Show the answer when you are ready</summary>**Hello World**</details>

Though Binary is the fundamental way computers communicate, it begs the question how does binary make so many different things?  
From rendering pixels to creating network connections, to generating text.  

<details> <summary>Breakdown of binary communication between computers</summary>
A computer breaks all forms of communication down to natural forms when moving between computer components.  

We either use electricity or light to translate the "data" we want to send.  

There are many means of sending the data, just as we drive many different types of cars or have different methods of travel, so does computer communications. Computers can communicate through copper wires (ethernet cables) via electricity, light (optical cables), or even radio waves and other networking infrastructure.  

However, regardless of means of transportation all electronic communication is translated using either light, or electrical pulses. These pulses generate the binary values computers use to create the programs we use every day. 
</details>

### 

*** 
## Why does this matter?

Binary by itself is still all just 0's and 1's. These are all just raw "yes"(1)/"no"(0) switches.  

For a computer to portray the binary appropriately we need to tell the computer how those 0's and 1's are represented.  This is done by using _interpreting systems_ (encoding systems, file formats, standards).  This ultimately means that if we do not give the computer context on what the binary is, then all those 1's and 0's will only remain 1's and 0's.

These interpreting systems allow us to represent colors, text, numbers, all based on the context given to a computer. 

The binary of 11011011 could represent the following:  
Translated using ASCII: 11011011 = 'k'  
Translated into a color using RGB: 11011011 = Gainsboro Grey  
Translated into a number: 11011011 = 219

Depending on the context a single set of 8 binary values can change dramatically. 

## Binary - From Computer to Code
Now in computers binary is used in sets and not as individual components.

The smallest set of binary that we use is called a Bit - which is a single binary value; a single 1 or 0.  Then the next step from a Bit is a Nibble or 4-bits together; 1010.  After a Nibble we get a Byte - 8 Bits in a row: 11001100. 

This is just the start as there are commonly used terms for the number of bits that we want to represent:
|  # of Bits  | Name of Grouping |
|:-----------:|:----------------:|
|   1 - bit   |       bit        |
|   4 - bits  |      nibble      |
|   8 - bits  |       byte       |
|  16 - bits  |       word       |
|  32 - bits  |      dword       |
|  64 - bits  |      qword       |
|   5 - bits  |      nickle      |
|  10 - bits  |      deckle      |

_note - nickle and deckle are uncommon and are here for historical use._

These terms are also dependent on the context of what we are talking about.  The terms of using bits and bytes could represent architectures of a computer like the x86 or x64 architectures, it can also be a representation of the amount of upload or download speeds on the internets, how much storage a device has, and so much more. 

With all these different terminologies, and even depending about the date we are talking about ( i.e. 1965 vs 1975 ) the size of data could range wildly. 

For this course and going forward we will use the term bit to represent a single 0 or 1, the term nibble to represent 4 bits, and the term byte to represent 8 bits. If there is any other context that will be directly and explicitly stated as such. 

### Bytes by the Unit:
Bytes represent so many things in our day to day lives, from how much storage our computers and phones can have in persistent (or continuous without change) storage, to the speed at which our internet goes, we have standard metrics that are used.  The most confusing part of this is there are two types of metrics to the Byte used widely: the Decimal Metric (in terms of the "SI" Standard International System of Units) and the Binary Metric (Using the International Electrotechnical Commission "IEC" Standard): 

|-----Decimal (Base 10)-----|---------Binary (Base 2)---------|

|    Value    |  SI  |   Metric   |    Value    |  IEC  |   Metric   |
|:-----------:|:----:|:----------:|:-----------:|:-----:|:----------:|
|   $10^0$    |   b  |    bit     |    $2^0$    |   b   |     bit    |
|   $10^1$    |  dB  |  decabit   |    $2^3$    |   B   |    Byte    |
|   $1000$    |  kB  |  kilobit   |    $1024$   |  KiB  |  KiloByte  |
|   $1000^2$  |  MB  |  megabit   |   $1024^2$  |  MiB  |  MegaByte  |
|   $1000^3$  |  GB  |  gigabit   |   $1024^3$  |  GiB  |  GigaByte  |
|   $1000^4$  |  TB  |  terabit   |   $1024^4$  |  TiB  |  TeraByte  |

In this class we are going to use the Binary version of everything unless explicitly stated. 

### Binary to Decimal Conversion:
 * Every bit in a byte starts counting from right to left. 
 * Since bits are a binary expression - each bit is a power of 2 starting at 0
  * Each bit in an 8 bit expression is either a 1 (on or active) or 0 (off or inactive)
 * Every bit to the left increases the value by another factor of 2
  * a 2 bit value could be 11, 10, 01, or 00; in decimal that is 3, 2, 1 or 0
  * a 3 bit value could be 111, 110, 101, 100, 011, 010, 001, or 000; 7, 6, 5, 4, 3, 2, 1, or 0. 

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

### Binary to Hexadecimal Conversion:
The conversion from base 2 to base 16 is a little different.  Since Hexadecimal is base 16 we need to use 4-bits (a nibble) to create 1 hex-character.  
In hexadecimal the values are 0 through 9, A, B, C, D, E, and F.  A through F can be thought of as the decimal equivalent of 10 to 15.  This means we can look at binary to Hex through the following lens:

|  Binary  |  Decimal  |  Hex  |
|:--------:|:---------:|:-----:|
|   0000   |     0     |   0   |
|   0001   |     1     |   1   |
|   0010   |     2     |   2   |
|   0011   |     3     |   3   |
|   0100   |     4     |   4   |
|   0101   |     5     |   5   |
|   0110   |     6     |   6   |
|   0111   |     7     |   7   |
|   1000   |     8     |   8   |
|   1001   |     9     |   9   |
|   1010   |    10     |   A   |
|   1001   |    11     |   B   |
|   1100   |    12     |   C   |
|   1101   |    13     |   D   |
|   1110   |    14     |   E   |
|   1111   |    15     |   F   |

Now instead of staring at 16 binary digits, we can think in 4 hex digits. Programmers love hex because:
* It compresses binary into something compact but still directly tied to the underlying bit structure.
* Memory addresses, machine instructions, and color codes are naturally byte-sized (8 bits), and two hex digits = 1 byte.
* Debugging low-level stuff (assembly, memory dumps, networking packets) is humanly possible only if you use hex instead of raw binary.

__So hex is basically “human-friendly binary.”__

### Why Hex → Decimal Matters

Decimal (base-10) isn’t for computers—it’s for humans, because that’s our cultural counting system. You use decimal when:
* Explaining or reasoning: If a program is looping 255 times, you want to say `255` instead of `FF` or `11111111`.
* User-facing numbers: A game score, a price in an app, a file size in MB—all should be in decimal because it’s intuitive for people.
* Bridging abstraction: Decimal makes sense at the “business logic” layer of code, where you care about real-world quantities, not hardware bytes.

***

### Putting It Together

Think of it like translation tiers:

* Binary (base-2) → Machine’s native tongue, raw electrical states.  
* Hex (base-16) → Programmer’s shorthand for binary; compact, aligns perfectly with bytes.  
* Decimal (base-10) → Human reasoning layer, tied to everyday quantities.  

They matter at different layers of abstraction:

* **Binary** for the machine.  
* **Hex** when programmers need to see the machine’s guts without going insane.  
* **Decimal** when humans need to make sense of quantities, iterations, or results.  

---

### Example: RGB Color Codes

Say you’re dealing with RGB color codes. A bright red pixel is:

- **Binary:** `11111111 00000000 00000000`  
- **Hex:** `#FF0000`  
- **Decimal:** `(255, 0, 0)`  

All three describe the same thing, but which one you use depends on context.