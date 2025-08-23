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
|   $10^0$    |   b  |     bit    |    $2^0$    |   b   |     bit    |
|   $10^1$    |  dB  |  decabit   |    $2^3$    |   B   |    Byte    |
|   $1000$    |  kB  |  kilobit   |    $1024$   |  KiB  |  KiloByte  |
|   $1000^2$  |  MB  |  megabit   |   $1024^2$  |  MiB  |  MegaByte  |
|   $1000^3$  |  GB  |  gigabit   |   $1024^3$  |  GiB  |  GigaByte  |
|   $1000^4$  |  TB  |  terabit   |   $1024^4$  |  TiB  |  TeraByte  |
