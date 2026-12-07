# Data Storage

## Bits and their storage

Inside today’s computers all information is encoded as patterns of 0s and 1s called **bits** (short for binary digits).

Bit patterns are used to represent information.

### Gates and Flip-flops

A device that produces the output of a Boolean operation when given the
operation’s input values is called a **gate**, or sometimes a **logic gate**.

**A logic gate is a hardware abstraction that is modeled by a Boolean function.**

![Logical Gates](images/logical-gates.png)

![Logical Gates Notations](images/logical-gates-notations.png)

#### Flip-flop Circuit

A flip-flop is a circuit that produces an output value of 0 or 1, which remains constant until a pulse (a temporary change to a 1 that returns to 0) from another circuit causes it to shift to the other value.

**The output can be set to “remember” a zero or a one under control of external stimuli.**

![Flip-flop circuit](images/flip-flop-1.png)

![Demonstration of flip-flop circuit](images/flip-flop-2.png)

![Different version of a flip-flop circuit](images/flip-flop-3.png)

#### Combinatorial and Sequential Logic

![Two types of logic](images/types-of-logic.png)

#### Essential Knowledge

- Binary data is processed by physical layers of computing hardware, including gates, chips, and components.
- Hardware is built using multiple levels of abstractions, such as transistors, logic gates, chips, memory, motherboards, special purposes cards, and storage devices.

### Hexadecimal notation

A long string of bits is often called a **stream**. Hexadecimal notation uses a single symbol to represent a pattern of **four bits**. The common prefix is `0x` in front of hexadecimal numbers.

Math subscripts to indicate the base of a non-decimal number:
  - the hexadecimal value for $15_{10}$ is $F_{16}$

![Hexadecimal Encoding System](images/hexadecimal-encoding-system.png)

### Main memory

#### Cells

Main memory is organized in manageable units called **cells**, a typical cell size being 8 bits.

You can envision the bits within a memory cell as being arranged in a row:

- The left end of this row is called the **high-order end**, and the right end is called the **low-order end**.
- The leftmost bit is called either the high-order bit or the **most significant bit** in reference to the fact that if the contents of the cell were interpreted as representing a numeric value, this bit would be the most significant digit in the number.
- The rightmost bit is referred to as the **low-order bit** or the **least significant bit**.

![Memory cell organization](./images/memory-cell.png)

#### Address

An **address** identifies an individual cell in main memory.

Because a computer’s main memory is organized as individual, addressable cells, the cells can be accessed independently as required. To reflect the ability to access cells in any order, a computer’s main memory is often called **random access memory (RAM)**

![Memory cells and addresses](./images/memory-cells-addresses.png)

#### Measuring Memory Capacity

| Unit     |  Symbol |        Equivalent |
| -------- | ------: | ----------------: |
| Bit      | bit (b) |            0 or 1 |
| Byte     |       B |            8 bits |
| Kibibyte |     KiB |   1,024 B = 2¹⁰ B |
| Mebibyte |     MiB | 1,024 KiB = 2²⁰ B |
| Gibibyte |     GiB | 1,024 MiB = 2³⁰ B |
| Tebibyte |     TiB | 1,024 GiB = 2⁴⁰ B |

**Important:** KB, MB, GB technically refer to decimal units (1,000), while KiB, MiB, GiB are binary units (1,024). For computer memory, the binary units are often what you want.

### Mass Storage

Due to the volatility and limited size of a computer’s main memory, most computers have additional memory devices called mass storage (or secondary storage) systems.

- magnetic disks
- CDs, DVDs
- magnetic tapes
- flash drives and solid-state drives

#### Magnetic Systems

The magnetic disk or **hard disk drive (HDD)** contains a thin, spinning disk with magnetic coating that is used to hold data.

![Disk Storage System](./images/disk-storage-system.png)

#### Optical Systems

##### Compact Disk (CD)

These disks are 12 centimeters (approximately 5 inches) in diameter and consist of reflective material covered with a clear protective coating.

Information is recorded on them by creating variations in their reflective surfaces.

This information can then be retrieved by means of a laser that detects irregularities on the reflective surface of the CD as it spins.

Traditional CDs have capacities in the range of 600 to 700MB.

![CD storage format](./images/cd-storage.png)

##### DVDs (Digital Versatile Disks)

DVDs are constructed from multiple, semi-transparent layers that serve as distinct surfaces when viewed by a precisely focused laser.

They provide storage capacities of several GB.

##### BDs (Blu-ray Disks)

Uses Blu-ray technology, which uses a laser in the blue-violet spectrum of light (instead of red), is able to focus its laser beam with very fine precision.

BDs provide over five times the capacity of a DVD.

#### Flash Drives

Mass storage systems based on magnetic or optic technology uses physical motion such as spinning disks, moving read/write heads, and aiming laser beams to store and retrieve data. Data storage and retrieval is slow compared to the speed of electronic circuitry.

##### Flash Memory Technology

In a flash memory system, bits are stored by sending electronic signals directly to the storage medium where they cause electrons to be trapped in tiny chambers of silicon dioxide, thus altering the characteristics of small electronic circuits.

Although data stored in flash memory systems can be accessed in small, byte-size units as in RAM applications, current technology dictates that stored data be erased in large blocks.

- repeated erasing slowly damages the silicon dioxide chambers
- current flash memory technology is not suitable for general main memory applications where its contents might be altered many times a second.

##### Devices

Flash memory devices called **_flash drives_**, with capacities of hundreds of GBs, are available for general mass storage applications.

Larger flash memory devices called **SSDs (solid-state drives)** are explicitly designed to take the place of magnetic hard disks.

- SSD sectors suffer from the more limited lifetime of all flash memory technologies, but the use of wear-leveling techniques can reduce the impact of this by relocating frequently altered data blocks to fresh locations on the drive.

Another application of flash technology is found in **SD (Secure Digital) memory cards** (or just SD cards).

**SDHC (High Capacity) memory cards** can provide up to 32 GBs and the next generation **SDXC (Extended Capacity) memory cards** can exceed a TB

### Representing Information as Bit Patterns

#### Representing Text

**ASCII** (American Standard Code for Information Interchange) uses bit patterns of length seven.

- extended to an eight-bit-per-symbol format by adding a 0 at the most significant end of each of the seven-bit patterns

![ASCII "Hello"](./images/ascii-hello.png)

**Unicode** uses a unique pattern of up to 21 bits to represent each symbol.

**Unicode Transformation Format 8-bit (UTF-8)**

When the **Unicode character set** is combined with the **Unicode Transformation Format 8-bit (UTF-8)** encoding standard:

- original ASCII characters can still be represented with 8 bits
- while the thousands of additional characters from other languages can be represented by 16 bits.
- UTF-8 uses 24- or 32-bit patterns to represent more obscure Unicode symbols, leaving ample room for future expansion.

A file consisting of a long sequence of symbols encoded using ASCII or Unicode is often called a **text file**.

![Encoding text in UTF-8](images/encoding-text-utf-8.png)

![Encoding text in UTF-8 Example](images/encoding-utf-8-example.png)

#### Representing Images

One means of representing an image is to interpret the image as a collection of dots, each of which is called a **pixel**, short for "picture element."

The appearance of each pixel is then encoded and the entire image is represented as a collection of these encoded pixels. Such a collection is called a **bit map**.

#### Representing Sound

The most generic method of encoding audio information for computer storage and manipulation is to sample the amplitude of the sound wave at regular intervals and record the series of values obtained.

### The Binary System

![The base ten and binary systems](./images/binary-systems-1.png)

![Decoding binary representation 100101](./images/binary-values.png)

#### Find the binary representation of a positive integer

![The algorithm](./images/find-binary-value-1.png)

![Applying the algorithm](./images/find-binary-value-2.png)

#### Binary Addition

![Binary Addition](images/binary-addition.png)

#### Fractions in Binary

We use a radix point in the same role as the decimal point in decimal notation.

- digits to the left of the point represent the integer part (whole part)
- digits to the right represent the fractional part of the value
  - their positions are assigned fractional quantities

![Fractions in binary](./images/fractions-in-binary.png)

### Storing Integers

#### Two's Complement Notation

1. Uses a **fixed number of bits** to represent each of the values in the system
2. **sign bit** - the leftmost bit of a bit pattern indicates the sign of the value represented

![Two's complement notation systems](./images/twos-complement.png)

- They are identical when read from right to left, up to and including the first 1
- From there on, the patterns are complements of one another

![Encoding the value - 6 in two’s complement notation using 4 bits](./images/twos-complement-rel.png)

##### Addition in Two’s Complement Notation

Same algorithm that we used for binary addition, except that all bit patterns, including the answer, are the same length, **any extra bit generated on the left of the answer by a final carry must be truncated**.

![Addition problems converted to two’s complement notation](./images/twos-complement-add.png)

##### The Problem of Overflow

When using two’s complement with patterns of 4 bits, the largest positive integer that can be represented is 7, and the most negative integer is -8.
In particular, the value 9 can not be represented, which means that we cannot hope to obtain the correct answer to the problem 5 + 4.
In fact, the result would appear as - 7 . This phenomenon is called **overflow**.

Today, it is common to use patterns of 32 bits for storing values in two’s complement notation, allowing for positive values as large as 2,147,483,647 to accumulate before overflow occurs.

#### Excess Notation

Same as two's complement but sign bit is reversed.

![An excess eight conversion table](./images/excess-notation.png)

### Storing Fractions

#### Floating-Point Notation

Stores not only the pattern of 0s and 1s representing its binary representation but also the position of the radix point.

**Using 8 bits**

1. We first designate the high-order bit of the byte as the sign bit - 0 means nonnegative
2. We divide the remaining 7 bits of the byte into two groups
   - the exponent field
   - the mantissa field
3. Designate the 3 bits following the sign bit as the exponent field and the remaining 4 bits as the mantissa field

![Floating-point notation components](./images/floating-point.png)

**To decode the byte**

Suppose a byte consists of the bit pattern 01101011

1. We first extract the mantissa and place a radix point on its left side, obtaining: **.1011**
2. Extract the contents of the exponent field (110) and interpret it as an integer stored using the 3-bit excess method
   - Thus, the pattern in the exponent field in our example represents a positive 2
   - This tells us to move the radix in our solution to the right by 2 bits
   - A negative exponent would mean to move the radix to the left
3. **We obtain 10.11** which is the binary representation for 2.75

**To store a value using floating-point notation, we reverse the preceding process**

To encode 1.125 -> (1 + 1/8):

1. We express it in binary notation and obtain 1.001
2. We copy the bit pattern into the mantissa field from left to right, **starting with the leftmost 1** in the binary representation
   - At this point, the byte looks like this: \_\_\_\_1001
3. Fill in the exponent field
   1. we imagine the contents of the mantissa field with a radix point at its left
   2. determine the number of bits and the direction the radix must be moved to obtain the original binary number
   3. write that number in excess notation (3bits) -> 101
4. We fill the sign bit with 0 because the value being stored is nonnegative -> 0.101.1001

**IMPORTANT**

The rule is to copy the bit pattern appearing in the binary representation from left to right, starting with the leftmost 1.
To clarify, consider the process of storing the value 3/8, which is .011 in binary notation.
In this case, the mantissa will be:

\_\_\_\_1100

NOT \_\_\_\_0110

Representations that conform to this rule are said to be in normalized form.

Many of today’s computers support a 32 bit form of this notation called **Single Precision Floating Point**. This format uses 1 bit for the sign, 8 bits for the exponent (in an excess notation), and 23 bits for the mantissa.
Another form, called **Double Precision Floating Point**, uses 64 bits and provides a precision of 15 decimal digits.

**Additional information**

![IEEE 754 Floating Point Format](images/IEEE-754-floating-point-format.png)
