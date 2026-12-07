---

title: "CS Notes"
---

```{=typst}
#pagebreak()
```

# Data Storage

## Bits and their storage

### Bits and Bit Patterns

Inside today’s computers all information is encoded as patterns of 0s and 1s called **bits** (short for binary digits).
Bit Patterns are used to represent information.

### Gates and Flip-flops

A device that produces the output of a Boolean operation when given the
operation’s input values is called a **gate**, or sometimes a **logic gate**.

- **A logic gate is a hardware abstraction that is modeled by a Boolean function.**

![Logical Gates](images/logical-gates.png)

**Flip-Flop Circuit**

A flip-flop is a fundamental
unit of computer memory. It is a circuit that produces an output value
of 0 or 1, which remains constant until a pulse (a temporary change to
a 1 that returns to 0) from another circuit causes it to shift to the other
value.

- **In other words, the output can be set to “remember” a zero or a one
  under control of external stimuli.**

![Flip-flop circuit](images/flip-flop-1.png)

![Demonstration of flip-flop circuit](images/flip-flop-2.png)

![Different version of a flip-flop circuit](images/flip-flop-3.png)

![Two types of logic](images/types-of-logic.png)

![Logical Gates Notations](images/logical-gates-notations.png)

    Essential knowledge
    - Binary data is processed by physical layers of computing hardware, including gates, chips, and components.
    - Hardware is built using multiple levels of abstractions, such as transistors, logic gates, chips, memory, motherboards, special purposes cards, and storage devices.

### Hexadecimal notation

A long string of bits is often called a **stream**

To simplify the representation of long bit patterns we use a
shorthand notation called **hexadecimal notation**

- bit patterns within a machine tend to have lengths in multiples of four
- hexadecimal notation uses a single symbol to represent a pattern of four bits
- math subscripts to indicate the base of a non-decimal number
  - the hexadecimal value for $15_{10}$ is $F_{16}$
- the common prefix “0x” in front of our
  hexadecimal numbers

![Hexadecimal Encoding System](images/hexadecimal-encoding-system.png)

## Main Memory

For the purpose of storing data, a computer contains a large collection of circuits (such as flip-flops), each capable of storing a single bit. This bit reservoir is known as the machine’s main memory.

- A computer’s main memory is organized in manageable units called **cells**
- a typical cell size being eight bits
- A string of eight bits is called a byte

Although there is no left or right within a computer, we normally envision the bits within a memory cell as being arranged in a row. The left end of this row is called the **high-order end**, and the right end is called the **low-order end**. The leftmost bit is called either the high-order bit or the **most significant bit** in reference to the fact that if the contents of the cell were interpreted as representing a numeric value, this bit would be the most significant digit in the number. Similarly, the rightmost bit is referred to as the **low-order bit** or the **least significant bit**.

![Memory cell organization](/images/memory-cell.png)

- To identify individual cells in a computer’s main memory, each cell is assigned a unique “name,” called its **address**.
- Such an addressing system not only gives us a way of uniquely identifying each cell but also associates an order to the cells such as "the next cell" or "the previous cell."
- Assigning an order to both the cells in main memory and the bits within each cell makes the entire collection of bits within a computer’s main memory is essentially ordered in one long row
- Pieces of
  this long row can therefore be used to store bit patterns that may be longer
  than the length of a single cell - store a string of 16
  bits merely by using two consecutive memory cells

![Memory cells and addresses](/images/memory-cells-addresses.png)

Because a computer’s main memory is organized as individual, addressable cells, the cells can be accessed independently as required. To reflect the ability to access cells in any order, a computer’s main memory is often called **random access memory (RAM)**

### Measuring Memory Capacity

It is convenient to design main memory systems in which the total number of cells is a power of two.

| Unit     |  Symbol |        Equivalent |
| -------- | ------: | ----------------: |
| Bit      | bit (b) |            0 or 1 |
| Byte     |       B |            8 bits |
| Kibibyte |     KiB |   1,024 B = 2¹⁰ B |
| Mebibyte |     MiB | 1,024 KiB = 2²⁰ B |
| Gibibyte |     GiB | 1,024 MiB = 2³⁰ B |
| Tebibyte |     TiB | 1,024 GiB = 2⁴⁰ B |

**Important:** KB, MB, GB technically refer to decimal units (1,000), while KiB, MiB, GiB are binary units (1,024). For computer memory, the binary units are often what you want.

## Mass Storage

Due to the volatility and limited size of a computer’s main memory, most
computers have additional memory devices called mass storage (or secondary storage) systems.

- magnetic disks
- CDs, DVDs
- magnetic tapes
- flash drives and solid-state drives

### Magnetic Systems

The most common example in use today is the magnetic disk or hard disk drive (HDD), in which a thin, spinning disk with magnetic coating is used to hold data.

![Disk Storage System](images/disk-storage-system.png)

    Essential knowledge
    - The bandwidth of a system is a measure of bit rate—the amount of data (measured in bits) that can be sent in a fixed amount of time.
    - The latency of a system is the time elapsed between the transmission and the receipt of a request.

### Optical Systems

Another class of mass storage systems applies optical technology.

- **Compact Disk (CD)**
  - These disks are 12 centimeters (approximately 5 inches) in diameter and consist of reflective material covered with a clear protective coating.
  - Information is recorded on them by creating variations in their reflective surfaces.
  - This information can then be retrieved by means of a laser that detects irregularities on the reflective surface of the CD as it spins.
  - Traditional CDs have capacities in the range of 600 to 700MB

![CD storage format](images/cd-storage.png)

- **DVDs (Digital Versatile Disks)**
  - are constructed from multiple, semi-transparent layers that serve as distinct surfaces when viewed by a precisely focused laser
  - provide storage capacities of several GB

- **BDs (Blu-ray Disks)**
  - Uses Blu-ray technology, which uses a laser in the blue-violet spectrum of light (instead of red), is able to focus its laser beam with very fine precision.
  - provide over five times the capacity of a DVD

### Flash Drives

Mass storage systems based on magnetic or optic technology uses physical motion such as spinning disks, moving read/write heads, and aiming laser beams to store and retrieve data.
Data storage and retrieval is slow compared to the speed of electronic circuitry

**Flash Memory Technology**

In a flash memory system, bits are stored by sending electronic signals directly to the storage medium where they cause electrons to be trapped in tiny chambers of silicon dioxide, thus altering the characteristics of small electronic circuits.

Although data stored in flash memory systems can be accessed in small, byte-size units as in RAM applications, current technology dictates that stored data be erased in large blocks.

- repeated erasing slowly damages the silicon dioxide chambers
- current flash memory technology is not suitable for general main memory applications where its contents might be altered many times a second.

**Devices:**

Flash memory devices called **_flash drives_**, with capacities of hundreds of GBs, are available for general mass storage applications

Larger flash memory devices called **SSDs (solid-state drives)** are explicitly designed to take the place of magnetic hard disks.

- SSD sectors suffer from the more limited lifetime of all flash memory technologies, but the use of wear-leveling techniques can reduce the impact of this by relocating frequently altered data blocks to fresh locations on the drive.

Another application of flash technology is found in **SD (Secure Digital)memory cards** (or just SD cards).

- These provide up to two GBs of storage and are packaged in a plastic-rigged wafer about the size of a postage stamp. (SD cards are also available in smaller mini and micro sizes.)

**SDHC (High Capacity) memory cards** can provide up to 32 GBs and the next generation **SDXC (Extended Capacity) memory cards** can exceed a TB

## Representing Information as Bit Patterns

### Representing Text

Information in the form of text is normally represented by means of a code in which each of the different symbols in the text (such as the letters of the alphabet and punctuation marks) is assigned a unique bit pattern. The text is then represented as a long string of bits in which the successive patterns represent the successive symbols in the original text.

**ASCII** (American Standard Code for Information Interchange)

- uses bit patterns of length seven
- extended to an eight-bit-per-symbol format by adding a 0 at the most significant end of each of the seven-bit patterns

![ASCII "Hello"](images/ascii-hello.png)

**Unicode**

- uses a unique pattern of up to 21 bits to represent each symbol

**Unicode Transformation Format 8-bit (UTF-8)**

When the **Unicode character set** is combined with the **Unicode Transformation Format 8-bit (UTF-8)** encoding standard:

- original ASCII characters can still be represented with 8 bits
- while the thousands of additional characters from other languages can be represented by 16 bits.
- UTF-8 uses 24- or 32-bit patterns to represent more obscure Unicode symbols, leaving ample room for future expansion

A file consisting of a long sequence of symbols encoded using ASCII or Unicode is often called a **text file**

![Encoding text in UTF-8](images/encoding-text-utf-8.png)

![Encoding text in UTF-8 Example](images/encoding-utf-8-example.png)

### Representing Numeric Values

Storing information in terms of encoded characters is inefficient when the information being recorded is purely numeric.

By using binary notation, we can store any integer in the range from 0 to 65535 in 16 bits for example.

**Common forms of binary notation**

- two's complement notation is common for storing whole numbers (both positive and negative values)
- floating-point notation for representing numbers with fractional parts

### Representing Images

One means of representing an image is to interpret the image as a collection of dots, each of which is called a **pixel**, short for "picture element."

The appearance of each pixel is then encoded and the entire image is represented as a collection of these encoded pixels. Such a collection is called a **bit map**.

### Representing Sound

The most generic method of encoding audio information for computer storage and manipulation is to sample the amplitude of the sound wave at regular intervals and record the series of values obtained.

## The Binary System

### Binary Notation

![The base ten and binary systems](images/binary-systems-1.png)

![Decoding binary representation 100101](images/binary-values.png)

**An algorithm for finding the binary representation of a positive integer**

![The algorithm](images/find-binary-value-1.png)

![Applying the algorithm](images/find-binary-value-2.png)

### Binary Addition

![Binary Addition](images/binary-addition.png)

### Fractions in Binary

To extend binary notation to accommodate fractional values, we use a radix point in the same role as the decimal point in decimal notation.

- digits to the left of the point represent the integer part (whole part)
- digits to the right represent the fractional part of the value
  - their positions are assigned fractional quantities

![Fractions in binary](images/fractions-in-binary.png)

## Storing Integers

### Two's Complement Notation

- Uses a fixed number of bits to represent each of the values in the system
- **sign bit** - the leftmost bit of a bit pattern indicates the sign of the value represented

![Two's complement notation systems](images/twos-complement.png)

There is a convenient relationship between positive and negative values of the same magnitude

- They are identical when read from right to left, up to and including the first 1
- From there on, the patterns are complements of one another
  - The complement of a pattern is the pattern obtained by reversing the values: 0 -> 1, 1 -> 0

![Encoding the value - 6 in two’s complement notation using 4 bits](images/twos-complement-rel.png)

### Addition in Two's Complement Notation

We apply the same algorithm that we used for binary addition, except that all bit patterns, including the answer, are the same length, any extra bit generated on the left of the answer by a final carry must be truncated

![Addition problems converted to two’s complement notation](images/twos-complement-add.png)

A major benefit of two’s complement notation:

- 7 - 5 can be written as 7 + (-5)
- a machine using two’s complement notation needs to know only how to add
- a circuit for addition combined with a circuit for negating a
  value is sufficient for solving both addition and subtraction problems

![Subtraction with two's complement](images/twos-complement-subtraction.png)

### The Problem of Overflow

When using two’s complement with patterns of 4 bits, the largest positive integer that can be represented is 7, and the most negative integer is -8.
In particular, the value 9 can not be represented, which means that we cannot hope to obtain the correct answer to the problem 5 + 4.
In fact, the result would appear as - 7 . This phenomenon is called **overflow**.

Today, it is common to use patterns of 32 bits for storing values in two’s complement notation, allowing for positive values as large as 2,147,483,647 to accumulate before overflow occurs.

## Excess Notation

Another method of representing integer values is **excess notation**

- each of the values in an excess notation system is represented by a bit pattern of the same length

**To establish an excess system:**

1. We first select the pattern length to be used
2. Then write down all the different bit patterns of that length in the order they would appear if we were counting in binary
3. We observe that the first pattern with a 1 as its most significant bit appears approximately halfway through the list
4. We pick this pattern to represent zero
5. The patterns following this are used to represent positive integers.
6. The patterns preceding it are used for negative integers

**Note** that one difference between an excess system and a two’s complement system is that the sign bits are reversed.

![An excess eight conversion table](images/excess-notation.png)

### Summary

![Numeral Systems](images/numeral-systems.png)

## Storing Fractions

### Floating-Point Notation

Stores not only the pattern of 0s and 1s representing its binary representation but also the position of the radix point

**Using 8 bits**

1. We first designate the high-order bit of the byte as the sign bit - 0 means nonnegative
2. We divide the remaining 7 bits of the byte into two groups
   - the exponent field
   - the mantissa field
3. Designate the 3 bits following the sign bit as the exponent field and the remaining 4 bits as the mantissa field

![Floating-point notation components](images/floating-point.png)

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

### Truncation Errors

**Truncation error**, or **round-off error** — part of the value being stored is lost because the mantissa field is not large enough.

![Truncation Error](images/truncation-error.png)

### Additional information

![IEEE 754 Floating Point Format](images/IEEE-754-floating-point-format.png)

![8-bit Floating-point Notation](images/8-bit-fp-notation.png)

## Data Compression

**data compression** - to reduce the size of the data involved while retaining the underlying information

### Generic Data Compression Techniques

Data compression schemes fall into two categories:

1. **lossless** schemes - do not lose information in the compression process
2. **lossy** schemes - may lead to the loss of information but often provide more compression than lossless ones
   - popular in settings in which minor errors can be tolerated, as in the case of images and audio

**1. run-length encoding**

- popular where the data being compressed consist of long sequences of the same value
- lossless
- replaces sequences of identical data elements with a code, indicating the element that is repeated and the number of times it occurs in the sequence

**2. frequency-dependent encoding**

- lossless
- a system in which the length of the bit pattern used to represent a data item is inversely related to the frequency of the item’s use
  - **The more often something appears, the fewer bits we use to represent it.**

**3. relative encoding, aka differential encoding**

In some cases, the stream of data to be compressed consists of units, each of which differs only slightly from the preceding one.

For example consecutive frames of a motion picture.

- record the differences between consecutive data units rather than entire units
- each unit is encoded in terms of its relationship to the previous unit
- can be implemented in either lossless or lossy form

**dictionary encoding**

The term dictionary refers to a collection of building blocks from which the message being compressed is constructed.

The message itself is encoded as a sequence of references to the dictionary.

### Compressing Images

**1. GIF (Graphic Interchange Format)**

- is a dictionary encoding system
- approaches the compression problem by reducing the number of colors that can be assigned to a pixel to only 256
- The red-green-blue combination for each of these colors is encoded using three bytes
- these 256 encodings are stored in a table (a dictionary) called the **palette**
- Each pixel in an image can then be represented by a single byte whose value indicates which of the 256 palette entries represents the pixel’s color
- is a lossy compression system when applied to arbitrary images because the colors in the palette may not be identical to the colors in the original image

**2. JPEG**

Developed by the **Joint Photographic Experts Group**

- encompasses several methods of image compression, each with its own goals
- provides a lossless mode however does not produce high levels of compression when compared to other JPEG options -> rarely used
- **JPEG baseline standard** has become the standard of choice in many applications

JPEG baseline standard:

- requires a sequence of steps, some of which are designed to take advantage of a human eye’s limitations

### Compressing Audio and Video

The most commonly used standards for encoding and compressing audio and video were developed by the **Motion Picture Experts Group (MPEG)** -> these standards themselves are called MPEG

MPEG encompasses a variety of standards for different applications

**1. Video Compression**

- in general, video compression techniques are based on video being constructed as a sequence of pictures in much the same way that motion pictures are recorded on film
- To compress such sequences, only some of the pictures, called I-frames, are encoded in their entirety
- The pictures between the I-frames are encoded using relative encoding techniques

That is, rather than encode the entire picture, only its distinctions from the prior image are recorded. The I-frames themselves are usually compressed with techniques similar to JPEG

**2. Audio Compression**

The best known system for compressing audio is **MP3**

The acronym MP3 is short for **MPEG layer 3**

Takes advantage of the properties of the human ear, removing those details that the human ear cannot perceive

- **temporal masking** - for a short period after a loud sound, the human ear cannot detect softer sounds that would otherwise be audible
- **frequency masking** - a sound at one frequency tends to mask softer sounds at nearby frequencies

Using MPEG and MP3 compression techniques, video cameras are able to record as much as an hour’s worth of video within 128MB of storage, and portable music players can store as many as 400 popular songs in a single GB

In contrast to the goals of compression in other settings, the goal of compressing audio and video is not necessarily to save storage space. Just as important is the goal of obtaining encodings that **allow information to be transmitted over today’s communication systems fast enough** to provide timely presentation.

**Audio and video compression systems are often judged by the transmission speeds required for timely data communication**

- speeds are normally measured in **bits per second (bps)**

| Unit | Name                |   Bits per second |
| ---- | ------------------- | ----------------: |
| Kbps | Kilobits per second |         1,000 bps |
| Mbps | Megabits per second |     1,000,000 bps |
| Gbps | Gigabits per second | 1,000,000,000 bps |

## Communication Errors

When information is transferred back and forth among different devices a chance exists that the bit pattern ultimately retrieved may not be identical to the original one.

To resolve such problems, a variety of encoding techniques have been developed to allow the detection and even the correction of errors.

Today, these techniques are largely built into the internal components of a computer system.

### Parity Bits

A simple method of detecting errors is based on the principle that if each bit pattern being manipulated has an odd number of 1s and a pattern with an even number of 1s is encountered, an error must have occurred.

**an encoding system in which each pattern contains an odd number of 1s**

- adding an additional bit, called a **parity bit**, to each pattern in an encoding system already available
- we assign the value 1 or 0 to this new bit so that the entire resulting pattern has an odd number of 1s
- -> a pattern with an even number of 1s indicates that an error has occurred and that the pattern being manipulated is incorrect

![The ASCII codes for the letters A and F adjusted for odd parity](images/parity-bit.png)

The parity system just described is called **odd parity**

Another technique is called **even parity** -> each pattern is designed to contain an even number of 1s

Today it is not unusual to find parity bits being used in a computer's main memory.
Although we envision these machines as having memory cells of 8-bit capacity, in reality, each has a capacity of 9 bits.

**Limitations**

If a pattern originally has an odd number of 1s and suffers two errors, it will still have an odd number of 1s

One means of minimizing this problem is sometimes applied to long bit patterns, such as the string of bits recorded in a sector on a magnetic disk. In this case, the pattern is accompanied by a collection of parity bits making up a **checkbyte**.

- Each bit within the checkbyte is a parity bit associated with a particular collection of bits scattered throughout the pattern
- one parity bit may be associated with every eighth bit in the pattern starting with the first bit
- while another may be associated with every eighth bit starting with the second bit

In this manner, a collection of errors concentrated in one area of the original pattern is more likely to be detected, since it will be in the scope of several parity bits.

Variations of this checkbyte concept lead to error
detection schemes known as **checksums** and **cyclic redundancy checks (CRC)**

### Error-Correcting Codes

**Hamming distance** - The Hamming distance between two bit patterns is the number of bits in which the patterns differ

The Hamming distance between the patterns representing A and B in the code is four, and the Hamming distance between B and C is three.

![An error-correcting code](images/hamming-distance.png)

**In the code above**:

- The important feature of the code above is that any two patterns are separated by a Hamming distance of at least three.
- If a single bit is modified in a pattern, the error can be detected since the result will not be a legal pattern.
  - We must change at least 3 bits in any pattern before it will look like another legal pattern
  - We can also figure out what the original pattern was.
  - The modified pattern will be a Hamming distance of only one from its original form but at least two from any of the other legal patterns.

![Decoding the pattern 010100 using the code above](images/hamming-distance-decoding.png)

Using this technique allows us to detect up to two errors per pattern and to correct one error.

If we designed the code so that each pattern was a Hamming distance of at least five from each of the others, we would be able to detect up to four errors per pattern and correct up to two.

Error-correcting techniques are used extensively to increase the reliability of computing equipment:

- high-capacity magnetic disk drives
- CDs

# Data Manipulation

## Computer Architecture

The circuitry in a computer that controls the manipulation of data is called the **central processing unit**, or **CPU**.

The CPUs found in today’s desktop computers and notebooks are packaged as small flat squares that would fit in the palm of one’s hand and whose **connecting pins** plug into a socket mounted on the machine’s **main circuit board** (called the **motherboard**). In smartphones, tablets, and other mobile computing devices, CPU’s are around half the size of a postage stamp. Due to their small size, these processors are called **microprocessors**.

### CPU Basics

A CPU consists of three parts:

the **arithmetic/logic unit**

- contains the circuitry that performs operations on data (such as addition and subtraction)

the **control unit**

- contains the circuitry for coordinating the machine’s activities

the **register unit**

- contains data storage cells (similar to main memory cells), called **registers**, that are used for temporary storage of information within the CPU

- Some of the registers within the register unit are considered **general-purpose registers** whereas others are **special-purpose registers**

![CPU and main memory connected via a bus](images/cpu-3-parts.png)

**General-purpose registers**

- serve as temporary holding places for data being manipulated by the CPU
- hold the inputs to the arithmetic/logic unit’s circuitry and provide storage space for results produced by that unit

**To perform an operation on data stored in main memory**

- the control unit transfers the data from memory into the general-purpose registers
- informs the arithmetic/logic unit which registers hold the data
- activates the appropriate circuitry within the arithmetic/logic unit, and tells the arithmetic/logic unit which register should receive the result.

For the purpose of transferring bit patterns, a machine’s CPU and main memory are connected by a collection of wires or traces called a **bus**

**Through this bus**

- the CPU extracts (reads) data from main memory by supplying the address of the pertinent/relevant memory cell along with an electronic signal telling the memory circuitry that it is supposed to retrieve the data in the indicated cell

- the CPU places (writes) data in memory by providing the address of the destination cell and the data to be stored together with the appropriate electronic signal telling main memory that it is supposed to store the data being sent to it

Based on this design, the task of adding two values stored in main memory involves more than the mere execution of the addition operation.

- The data must be transferred from main memory to registers within the CPU
- the values must be added with the result being placed in a register
- and the result must then be stored in a memory cell.

![Adding values stored in memory](images/cpu-add-from-memory.png)

### The Stored-Program Concept

A program, just like data, can be encoded as a sequence of bits and stored in main memory.

If the control unit is designed to extract the program from memory, decode the instructions, and execute them, then the program that the machine follows can be changed merely by changing the contents of the computer’s memory instead of rewiring the CPU

    Essential Knowledge Statements

    A sequence of bits may represent instructions or data.

The idea of storing a computer’s program in its main memory is called the **stored-program concept**

Originally everyone thought of programs and data as different entities:

- Data were stored in memory; programs were part of the CPU

In early computers, the steps that each device executed were built into the control unit as a part of the machine.

- early electronic computers were designed so that the CPU could be conveniently rewired
- the program that the machine followed could be changed by rewiring the CPU

```
Cache Memory

It is instructive to compare the memory facilities within a computer in relation to their functionality.

- Registers are used to hold the data immediately applicable to the operation at hand
- main memory is used to hold data that will be needed in the near future
- mass storage is used to hold data that will likely not be needed in the immediate future

Many machines are designed with an additional memory level, called cache memory.
Cache memory is a portion (perhaps several hundred KB) of high-speed memory located within the CPU itself.

In this special memory area, the machine attempts to keep a copy of that portion of main memory that is of current interest. In this setting, data transfers that normally would be made between registers and main memory are made between registers and cache memory.

Any changes made to cache memory are then transferred collectively to main memory at a more opportune time.
The result is a CPU that can execute its machine cycle more rapidly because it is not delayed by main memory communication.
```

![Typical Computer Memory Hierarchy](images/computer-memory-hierarchy.png)

## Machine Language

To apply the stored-program concept, CPUs are designed to recognize instructions encoded as bit patterns.

This collection of instructions along with the encoding system is called the **machine language**.

An instruction expressed in this language is called a machine-level instruction or, more commonly, a **machine instruction**.

![Machine/Assembler instruction/language definition](images/machine-assembler-language.png)

### The Instruction Repertoire

The list of machine instructions that a typical CPU must be able to decode and execute is quite short.

Once a machine can perform certain elementary but well-chosen tasks, adding more features does not increase the machine’s theoretical capabilities.

- beyond a certain point, additional features may increase such things as convenience but add nothing to the machine’s fundamental capabilities.

---

**Two philosophies of CPU architecture**:

**reduced instruction set computer (RISC)**

- a CPU should be designed to execute a minimal set of machine instructions
- RISC architecture - such a machine is efficient, fast, and less expensive to manufacture

**complex instruction set computer (CISC)**

- the ability to execute a large number of complex instructions, even though many of them are technically redundant
- CISC architecture - the more complex CPU can better cope with the ever-increasing complexities of today’s software
- programs can exploit a powerful, rich set of instructions, many of which would require a multi-instruction sequence in a RISC design

![Machine Language Philosophies](images/machine-language-philosophies.png)

---

Intel processors, used in PCs, are examples of CISC architecture;

PowerPC processors (developed by an alliance between Apple, IBM, and Motorola) are examples of RISC architecture and were used in the Apple Macintosh

As time progressed, the manufacturing cost of CISC was drastically reduced; thus Intel’s processors (or their equivalent from AMD—Advanced Micro Devices, Inc.) are now found in virtually all desktop and laptop computers (even Apple is now building computers based on Intel products).

While CISC secured its place in desktop computers, it has an insatiable thirst for electrical power.

In contrast, the company Advanced RISC Machine (ARM) has designed a RISC architecture specifically for low power consumption.

- Thus, ARM-based processors, manufactured by a host of vendors are readily found in game controllers, digital TVs, navigation systems, automotive modules, smartphones, and other consumer electronics.

**Regardless of the choice between RISC and CISC, a machine’s instructions can be categorized into three groupings:**

- (1) the data transfer group
- (2) the arithmetic/logic group
- (3) the control group.

![Machine Instruction Types](images/machine-instruction-types.png)

### Data Transfer

The data transfer group consists of instructions that request the movement of data from one location to another.

**NOTE** using terms such as transfer or move to identify this group of instructions is actually a misnomer (inaccurate name).

- It is rare that the data being transferred is erased from its original location
- The process involved in a transfer instruction is more like copying the data rather than moving it
- terms such as copy or clone better describe the actions of this group of instructions

**special terms are used when referring to the transfer of data between the CPU and main memory**

- A request to fill a general-purpose register with the contents of a memory cell is commonly referred to as a `LOAD` instruction
- a request to transfer the contents of a register to a memory cell is called a `STORE` instruction

An important group of instructions within the data transfer category consists of the commands for communicating with devices outside the CPU-main memory context (printers, keyboards, display screens, disk drives, etc.).

Since these instructions handle the input/output (I/O) activities of the machine, they are called **I/O instructions**

### Arithmetic/Logic

The arithmetic/logic group consists of the instructions that tell the control unit to request an activity within the arithmetic/logic unit.

The arithmetic/logic unit is capable of performing operations other than the basic arithmetic operations.

- Some of these additional operations are the Boolean operations `AND`, `OR`, and `XOR`

Another collection of operations available within most arithmetic/logic units allows the contents of registers to be moved to the right or the left within the register.

These operations are known as either `SHIFT` or `ROTATE` operations:

- `SHIFT` - the bits that “fall off the end” of the register are merely discarded
- `ROTATE` - the bits that “fall off the end” of the register are used to fill the holes left at the other end

### Control

The control group consists of those instructions that direct the execution of the program rather than the manipulation of data.

This group contains many of the more interesting instructions in a machine’s repertoire:

**the family of `JUMP` (or `BRANCH`) instructions**:

used to direct the CPU to execute an instruction other than the next one in the list.

These JUMP instructions appear in two varieties: **unconditional jumps** and **conditional jumps**.

An example of the unconditional jump would be: "Skip to Step 5"

An example of the conditional jump would be: "If the value obtained is 0, then skip to Step 5."

The distinction is that a conditional jump results in a "change of venue" only if a certain condition is satisfied

### Vole: An Illustrative Machine Language

Let us now consider how the instructions of a typical computer are encoded. We shall call the machine that we will use for our discussion the **Vole**

This hypothetical Vole processor has:

- 16 general-purpose registers
- 256 main memory cells, each with a capacity of 8 bits

![Vole Details](images/vole-details.png)

For referencing purposes, we label the registers with the values 0 through 15 and address the memory cells with the values 0 through 255.

![Dividing values stored in memory](images/dividing-machine-language.png)

![The architecture of the Vole](images/architecture-vole.png)

For convenience, we think of these labels and addresses as values represented in base two and compress the resulting bit patterns using hexadecimal notation.

The encoded version of a machine instruction consists of two parts: the **op-code** (short for operation code) field and the **operand** field.

- The bit pattern appearing in the op-code field indicates which of the elementary operations, such as `STORE`, `SHIFT`, `XOR`, and `JUMP`, is requested by the instruction.
- The bit patterns found in the operand field provide more detailed information about the operation specified by the op-code.

The entire machine language of our Vole machine consists of only twelve basic instructions.

- Each of these instructions is encoded using a total of 16 bits, represented by four hexadecimal digits
- The op-code for each instruction consists of the first 4 bits or, equivalently, the first hexadecimal digit
- The operand field of each instruction on the Vole consists of three hexadecimal digits (12 bits), and in each case (except for the `HALT` instruction, which needs no further refinement) clarifies the general instruction given by the op-code.

![The composition of a Vole instruction](images/vole-machine-instruction.png)

![Decoding the instruction 0x35A7](images/vole-decode-instruction.png)

Registers and main memory cells make no distinctions between the types of data they store; how a binary sequence is interpreted depends entirely upon the operations applied to it.

**NOTE** In reality, the instruction 0x35A7 is the bit pattern 0011010110100111.

![Vole Instruction Table](images/vole-instruction-table.png)

![An encoded version of instructions](images/vole-encoded-instructions.png)

## Program Execution

A computer follows a program stored in its memory by copying the instructions from memory into the CPU as needed.

Once in the CPU, each instruction is decoded and obeyed.

The order in which the instructions are fetched from memory corresponds to the order in which the instructions are stored in memory unless otherwise altered by a `JUMP` instruction.

---

**Two of the special purpose registers within the CPU:**

**the instruction register**: used to hold the instruction being executed

**the program counter**: contains the address of the next instruction to be executed

- thereby serving as the machine’s way of keeping track of where it is in the program

---

The CPU performs its job by continually repeating an algorithm that guides it through a three-step process known as the **machine cycle**.

The steps in the machine cycle are **fetch**, **decode**, and **execute**

**fetch**

- the CPU requests that main memory provide it with the instruction that is stored at the address indicated by the program counter.
- Since each instruction in our machine is two bytes long, this fetch process involves retrieving the contents of two memory cells from main memory.
- The CPU places the instruction received from memory in its instruction register and then increments the program counter by two so that the counter contains the address of the next instruction stored in memory. Thus, the program counter will be ready for the next fetch.

**decode**

- the instruction is now in the instruction register
- CPU decodes the instruction
  - which involves breaking the operand field into its proper components based on the instruction’s op-code

**execute**

- CPU then executes the instruction by activating the appropriate circuitry to perform the requested task

- For example
  - if the instruction is a load from memory
    - the CPU sends the appropriate signals to main memory
    - waits for main memory to send the data
    - then places the data in the requested register
  - if the instruction is for an arithmetic operation
    - the CPU activates the appropriate circuitry in the arithmetic/logic unit with the correct registers as inputs
    - waits for the arithmetic/logic unit to compute the answer and place it in the appropriate register.

Once the instruction in the instruction register has been executed, the CPU again begins the machine cycle with the fetch step. Observe that since the program counter was incremented at the end of the previous fetch, it again provides the CPU with the correct address.

![The machine cycle](images/machine-cycle.png)

![Information about comparing computer power](images/comparing-computer-power.png)

### An Example of Program Execution

Let us follow the machine cycle applied to the program presented above, which retrieves two values from main memory, computes their sum, and stores that total in a main memory cell.

We first need to put the program somewhere in memory - suppose the program is stored in consecutive addresses, starting at address 0xA0.

With the program stored in this manner, we can cause the machine to execute it by placing the address (0xA0) of the first instruction in the program counter and starting the machine

The CPU begins the fetch step of the machine cycle by extracting the instruction stored in main memory at location 0xA0 and placing this instruction (0x156C) in its instruction register

Notice that, in our machine, instructions are 16 bits (two bytes) long. Thus, the entire instruction to be fetched occupies the memory cells at both address 0xA0 and 0xA1

![The program stored in main memory ready for execution](images/machine-cycle-execution.png)

The CPU is designed to take this into account, so it retrieves the contents of both cells and places the bit patterns received in the instruction register, which is 16 bits long.

The CPU then adds two to the program counter so that this register contains the address of the next instruction

At the end of the fetch step of the first machine cycle, the program counter and instruction register contain the following data:

`Program Counter: 0xA2`

`Instruction Register: 0x156C`

Next, the CPU analyzes the instruction in its instruction register and concludes that it is to load register 0x5 with the contents of the memory cell at address 0x6C. This load activity is performed during the execution step of the machine cycle, and the CPU then begins the next cycle.

![Performing the fetch step of the machine cycle](images/machine-cycle-fetch.png)

This cycle begins by fetching the instruction 0x166D from the two memory cells starting at address 0xA2. The CPU places this instruction in the instruction register and increments the program counter to 0xA4. The values in the program counter and instruction register therefore become the following:

`Program Counter: 0xA4`

`Instruction Register: 0x166D`

Now the CPU decodes the instruction 0x166D and determines that it is to load register 0x6 with the contents of memory address 0x6D. It then executes the instruction. It is at this time that register 0x6 is actually loaded.

Since the program counter now contains 0xA4, the CPU extracts the next instruction starting at this address.

The result is that 0x5056 is placed in the instruction register, and the program counter is incremented to 0xA6.

The CPU now decodes the contents of its instruction register and executes it by activating the two’s complement addition circuitry with inputs being registers 0x5 and 0x6.

During this execution step, the arithmetic/logic unit performs the requested addition, leaves the result in register 0x0 (as requested by the control unit), and reports to the control unit that it has finished.

The CPU then begins another machine cycle.

Once again, with the aid of the program counter, it fetches the next instruction (0x306E) from the two memory cells starting at memory location 0xA6 and increments the program counter to 0xA8. This instruction is then decoded and executed. At this point, the sum is placed in memory location 0x6E.

The next instruction is fetched starting from memory location 0xA8, and the program counter is incremented to 0xAA. The contents of the instruction register (0xC000) are now decoded as the halt instruction. Consequently, the machine stops during the execute step of the machine cycle, and the program is completed.

## Arithmetic/Logic Instructions

### Logic Operations

`AND`, `OR`, and `XOR` - operations that combine two input bits to produce a single output bit.

These operations can be extended to **bitwise operations** that combine two strings of bits to produce a single output string by applying the basic operation to individual columns.

![Bitwise AND, OR and XOR operations](images/bitwise-ops.png)

One of the major uses of the `AND` operation is for placing 0s in one part of a bit pattern while not disturbing the other part.

There are many applications for this in practice, such as filtering certain colors out of a digital image represented in the RGB format.

What happens if the byte 00001111 is the first operand of an `AND` operation.

- Without knowing the contents of the second operand, we still can conclude that the four most significant bits of the result will be 0s.
- the four least significant bits of the result will be a copy of that part of the second operand

![Bitwise AND Operation](images/bitwise-and-op.png)

This use of the `AND` operation is an example of the process called **masking**. Here, one operand, called a **mask**, determines which part of the other operand will affect the result.

`AND` operations are useful when manipulating other types of **bit map** besides images, whenever a string of bits is used in which each bit represents the presence or absence of a particular object.

Where as the `AND` operation can be used to duplicate a part of a bit string while placing 0s in the nonduplicated part, the `OR` operation can be used to duplicate a part of a string while putting 1s in the nonduplicated part.

![Bitwise OR Operation](images/bitwise-or-op.png)

Consequently, whereas the mask 11011111 can be used with the `AND` operation to force a 0 in the third bit from the high-order end of a byte, the mask 00100000 can be used with the `OR` operation to force a 1 in that position.

A major use of the `XOR` operation is in forming the complement of a bit string. `XOR`ing any byte with a mask of all 1s produces the complement of the byte.

![Bitwise XOR Operation](images/bitwise-xor-op.png)

### Rotation and Shift Operations

Consider a register containing a byte of bits.
If we shift its contents 1 bit to the right, we imagine the rightmost bit falling off the edge and a hole appearing at the leftmost end.
What happens with this extra bit and the hole is the distinguishing feature among the various shift operations.

**circular shift**, also called a **rotation**

place the bit that fell off the right end in the hole at the left end

**logical shift**

discard the bit that falls off the edge and always fill the hole with a 0

Such shifts to the **left** can be used for **multiplying** two’s complement representations by two. **Division** by two can be accomplished by shifting the binary string to the **right**.

In either shift, care must be taken to preserve the sign bit when using certain notational systems. Thus, we often find right shifts that always fill the hole (which occurs at the sign bit position) with its original value.

Shifts that leave the sign bit unchanged are sometimes called **arithmetic shifts**.

### Arithmetic Operations

Although we have already mentioned the arithmetic operations of add, subtract, multiply, and divide, a few loose ends should still be connected.

First, we have already seen that subtraction can be simulated by means of addition and negation.
Moreover, multiplication is merely repeated addition and division is repeated subtraction. (Six divided by two is three because three two’s can be subtracted from six.)
For this reason, some small CPUs are designed with only the add or perhaps only the add and subtract instructions.

## Communicating with Other Devices

Main memory and the CPU form the core of a computer. In this section, we investigate how this core, which we will refer to as the computer, communicates with peripheral devices such as mass storage systems, printers, keyboards, mice, display screens, digital cameras, and even other computers.

### The Role of Controllers

Communication between a computer and other devices is normally handled
through an intermediary apparatus known as a **controller**.

In the case of a desktop computer, a controller may consist of circuitry permanently mounted on the computer’s motherboard or, for flexibility, it may take the form of an expansion board that plugs into a slot on the motherboard.

In either case, the controller connects via cables to peripheral devices within the computer case or perhaps to a connector, called a **port**, on the back of the computer where external devices can be attached.

These controllers are sometimes small computers themselves, each with its own memory circuitry and simple CPU that performs a program directing the activities of the controller.

**A controller translates messages and data back and forth between forms compatible with the internal characteristics of the computer and those of the peripheral device to which it is attached.**

**Meaning:**

- **Controller**: A piece of hardware that manages communication between the computer and a device.
- **Forms**: means formats or representations of data, the different ways the computer and a peripheral device represent and communicate information.
- **Internal characteristics of the computer**: How the computer represents and processes data, and how it communicates internally.
- **Peripheral device**: An external or additional device, such as a keyboard, mouse, printer, or storage drive.
- **Translates messages and data**: Converts information into a form that each side can understand.

Originally, each controller was designed for a particular type of device; thus, purchasing a new peripheral device often required the purchase of a new controller as well.

As computers became more prevalent, and the number of available peripherals greatly increased, communication standards arose to allow a single controller to handle many kinds of devices.

Successively faster versions of the **universal serial bus (USB)**, the **high definition multimedia interface (HDMI)** and **DisplayPort** are all examples of widely adopted standards for connecting peripheral devices to computers.

A single USB controller can be used as the interface between a computer and any collection of USB-compatible devices.

Each controller communicates with the computer itself by means of connections to the same bus that connects the computer’s CPU and main memory. From this position, it is able to monitor the signals being sent between the CPU and main memory as well as to inject its own signals onto the bus.

A **bus** is a communication system that carries data, addresses, and control signals between computer components.

There are three common categories of signals:

| Bus signal | Purpose                                                 |
| ---------- | ------------------------------------------------------- |
| Data       | Carries the actual information                          |
| Address    | Identifies where data should be read from or written to |
| Control    | Coordinates operations, such as reads and writes        |

With this arrangement, the CPU is able to communicate with the controllers attached to the bus in the same manner that it communicates with main memory.

**To send a bit pattern to a controller**:

1. the bit pattern is first constructed in one of the CPU’s general-purpose registers
2. an instruction similar to a `STORE` instruction is executed by the CPU to “store” the bit pattern in the controller

Likewise, to receive a bit pattern from a controller, an instruction similar to a `LOAD` instruction is used.

**memory-mapped I/O**

In some computer designs, the transfer of data to and from controllers is directed by the same `LOAD` and `STORE` op-codes that are already provided for communication with main memory.

In these cases, each controller is designed to respond to references to a unique set of addresses, while main memory is designed to ignore references to these locations.

Thus, when the CPU sends a message on the bus to store a bit pattern at a memory location that is assigned to a controller, the bit pattern is actually “stored” in the controller rather than main memory. Likewise, if the CPU tries to read data from such a memory location, as in a LOAD instruction, it will receive a bit pattern from the controller rather than from memory.

Such a communication system is called **memory-mapped I/O** because the computer’s input/output devices appear to the CPU to be in various memory locations.

An alternative to memory-mapped I/O is to provide special op-codes in the machine language to direct transfers to and from controllers. Instructions with these op-codes are called I/O instructions. As an example, if Vole followed this approach, it might include an instruction such as 0xF5A3 to mean “`STORE` the contents of register 0x5 in the controller identified by the bit pattern 0xA3.”

![Controllers attached to a machine’s bus](images/controllers-buses.png)

![A conceptual representation of memory-mapped I/O](images/memory-mapped-io.png)

### Direct Memory Access

Since a controller is attached to a computer’s bus, it can carry on its own communication with main memory during those nanoseconds in which the CPU is not using the bus. This ability of a controller to access main memory is known as **direct memory access (DMA)**, and it is a significant asset to a computer’s performance.

For instance, to retrieve data from a sector of a disk:

1.  the CPU can send requests encoded as bit patterns to the controller attached to the disk, asking the controller to read the sector and place the data in a specified area of main memory.
2.  The CPU can then continue with other tasks while the controller performs the read operation and deposits the data in main memory via DMA.

Thus, two activities will be performed at the same time. The CPU will be executing a program and the controller will be overseeing the transfer of data between the disk and main memory. In this manner, the computing resources of the CPU are not wasted during the relatively slow data transfer.

The use of DMA also has the detrimental effect of complicating the communication taking place over a computer’s bus.

Bit patterns must move between the CPU and main memory, between the CPU and each controller, and between each controller and main memory.

Coordination of all this activity on the bus is a major design issue. Even with excellent designs, the central bus can become an impediment (obstacle) as the CPU and the controllers compete for bus access.

This impediment is known as the **von Neumann bottleneck** because it is a consequence of the underlying **von Neumann architecture** in which a CPU fetches its instructions from memory over a central bus.

### Handshaking

The transfer of data between two computer components is rarely a one-way affair. Even though we may think of a printer as a device that receives data, the truth is that a printer also sends data back to the computer. After all, a computer can produce and send characters to a printer much faster than the printer can print them. If a computer blindly sent data to a printer, the printer would quickly fall behind, resulting in lost data.

Thus, a process such as printing a document involves a constant two-way dialogue, known as **handshaking**, in which the computer and the peripheral device exchange information about the device’s status and coordinate their activities.

Handshaking often involves a **status word**, which is a bit pattern that is generated by the peripheral device and sent to the controller.

The status word is a bit map in which the bits reflect the conditions of the device.

### Popular Communication Media

Communication between computing devices is handled over two types of paths: **parallel** and **serial**.
These terms refer to the manner in which signals are transferred with respect to each other.

**parallel communication**

- several signals are transferred at the same time, each on a separate "line."
- capable of transferring data rapidly but requires a relatively complex communication path

Example: a computer’s internal bus where multiple wires or traces are used to allow large blocks of data and other signals to be transferred simultaneously.

**serial communication**

- based on transferring signals one after the other over a single line
- serial communication requires a simpler data path than parallel communication, which is the reason for its popularity

USB and FireWire, which offer relatively high-speed data transfer over short distances of only a few meters, are examples of serial communication systems.

For slightly longer distances (within a home or office building), serial communication over Ethernet connections, either by wire or radio broadcast, are popular.

### Communication Rates

The rate at which bits are transferred from one computing component to another is measured in **bits per second (bps)**.

| Unit | Full Name            |   Bits per Second |
| ---- | -------------------- | ----------------: |
| bps  | Bits per second      |                 1 |
| Kbps | Kilobits per second  |             1,000 |
| Mbps | Megabits per second  |         1,000,000 |
| Gbps | Gigabits per second  |     1,000,000,000 |
| B/s  | Bytes per second     |             8 bps |
| KB/s | Kilobytes per second |         8,000 bps |
| MB/s | Megabytes per second |     8,000,000 bps |
| GB/s | Gigabytes per second | 8,000,000,000 bps |

For short distance communication, USB 3.0 and Thunderbolt provide transfer rates of multiple Gbps, which is sufficient for most multimedia applications.

The maximum rate available in a particular setting depends on the type of the communication path and the technology used in its implementation.

This maximum rate is often loosely equated to the communication path’s **bandwidth**, although the term bandwidth also has connotations of capacity rather than transfer rate.

To say that a communication path has a high bandwidth (or provides **broadband** service) means that the communication path has the ability to transfer bits at a high rate as well as the capacity to carry large amounts of information simultaneously.

```
The Multi-Core CPU

As technology provides ways of placing more and more circuitry on a silicon chip, the physical distinction between a computer’s components diminishes.

For instance, a single chip might contain a CPU and main memory. This is an example of the “system-on-a-chip (SoC)” approach in which the goal is to provide a complete apparatus in a single device that can be used as an abstract tool in higher-level designs.
In other cases, multiple copies of the same circuit are provided within a single device. This latter tactic originally appeared in the form of chips containing several independent gates or perhaps multiple flip-flops.

Today’s state of the art allows for more than one entire CPU to be placed on a single chip.
This is the underlying architecture of devices known as multi-core CPUs, which consist of two or more CPUs residing on the same chip along with shared cache memory.
Such devices simplify the construction of MIMD (Multiple Instruction, Multiple Data) systems and are readily available for use in home computers.
```

## Other Architectures

### Pipelining

Electric pulses travel through a wire no faster than the speed of light.

Since light travels approximately 30cm in a nanosecond (one billionth of a second), it requires at least 2 nanoseconds for the CPU to fetch an instruction from a memory cell that is 1 foot (30cm) away.

Consequently, to fetch and execute an instruction in such a machine requires several nanoseconds—which means that increasing the execution speed of a machine ultimately becomes a miniaturization problem.

However, increasing execution speed is not the only way to improve a computer’s performance.

The real goal is to improve the machine’s **throughput**, which refers to the total amount of work the machine can accomplish in a given amount of time.

**pipelining**

The technique of allowing the steps in the machine cycle to overlap.

In particular, while one instruction is being executed, the next instruction can be fetched, which means that more than one instruction can be in “the pipe” at any one time, each at a different stage of being processed.

Modern machine designs push the pipelining concept beyond our this example. They are often capable of fetching several instructions at the same time and actually executing more than one instruction at a time when those instructions do not rely on each other.

### Multiprocessor Machines

Pipelining can be viewed as a first step toward **parallel processing**, which is the performance of several activities at the same time.

However, true parallel processing requires more than one processing unit, resulting in computers known as multiprocessor or **multi-core** machines.

#### MIMD architecture

One strategy is to attach several processing units, each resembling the CPU in a single-processor machine, to the same main memory.

In this configuration, the processors can proceed independently yet coordinate their efforts by leaving messages to one another in the common memory cells.

For instance, when one processor is faced with a large task, it can store a program for part of that task in the common memory and then request another processor to execute it.

The result is a machine in which different instruction sequences are performed on different sets of data, which is called a **MIMD (multiple-instruction stream, multiple-data stream)** architecture, as opposed to the more traditional **SISD (single-instruction stream, single-data stream)** architecture.

#### SIMD architecture

A variation of multiple-processor architecture is to link the processors together so that they execute the same sequence of instructions in unison, each with its own set of data.

This leads to a **SIMD (single-instruction stream, multiple-data stream)** architecture.

Such machines are useful in applications in which the same task must be applied to each set of similar items within a large block of data.

#### Parallel Processing with Multiple Computers

This section could also be referred as **Distributed-Memory Architecture** or **Multicomputer Architecture**

Another approach to parallel processing is to construct large computers as conglomerates of smaller machines, each with its own memory and CPU.

A conglomerate means a collection of separate things grouped together to form a larger whole.

Within such an architecture, each of the small machines is coupled to its neighbors so that tasks assigned to the whole system can be divided among the individual machines.

Thus, if a task assigned to one of the internal machines can be broken into independent subtasks, that machine can ask its neighbors to perform these subtasks concurrently.

The original task can then be completed in much less time than would be required by a single-processor machine.

# Operating Systems

An **operating system** is the software that controls the overall operation of a computer.

## Operating System Architecture

### A Software Survey

A machine’s software is divided into two broad categories: **application software** and **system software**.

#### **Application software**

- consists of the programs for performing tasks particular to the machine’s utilization.
- meaning application software is a set of programs designed to help users perform specific tasks on a computer.
- spreadsheets, database systems, desktop publishing systems, accounting systems, program development software, and games

#### **System software**

- performs those tasks that are common to computer systems in general
- in a sense, the system software provides the infrastructure that the application software requires

Within the class of system software are two categories: **operating system** itself and the other consists of software units collectively known as **utility software**.

**Utility software**

- Programs that help maintain, manage, or add useful functions to the computer.
- Utility software performs important tasks that are not always included directly in the operating system.

Modern operating systems often include many utilities themselves.

**Examples of utility software**:

- **Disk formatting**: Prepares a storage device for use.
- **File copying**: Copies files from one storage device to another.
- **Compression**: Makes files smaller to save storage space.
- **Decompression**: Restores compressed files so they can be used.
- **Multimedia software**: Plays music and videos.
- **Network utilities**: Help manage or troubleshoot network connections.

**Distinction**

The **distinction between application software and utility software** can be **vague**.

From our point of view, the difference is whether the package is part of the computer’s "software infrastructure."
Thus, a new application may evolve to the status of a utility if it becomes a fundamental tool.

**Example:**

When still a research project, software for communicating over the Internet was considered application software; today, such tools are fundamental to most computer usage and would therefore be classified as utility software.

The **distinction between utility software and the operating system** is **equally vague**.

**Example:**

In particular, antitrust lawsuits in the United States and Europe have been founded on questions regarding whether units such as browsers and media players are components of Microsoft’s operating systems or utilities that Microsoft has included merely to squash competition.

![Software classification](images/software-classification.png)

### Components of an Operating System

#### User Interface

In order to perform the actions requested by the computer’s users, an operating system must be able to communicate with those users.

The portion of an operating system that handles this communication is often called the **user interface**.

Older user interfaces, called **shells**, communicated with users through textual messages using a keyboard and monitor screen.

More modern systems perform this task by means of a **graphical user interface (GUI)**

An important component within today’s GUI shells is the **window manager**, which allocates blocks of space on the screen, called windows, and keeps track of which application is associated with each window.

**NOTE:**

When an application wants to display something on the screen, it notifies the window manager, and the window manager places the desired image in the window assigned to the application.

In turn, when a mouse button is clicked, it is the window manager that computes the mouse’s location on the screen and notifies the appropriate application of the mouse action.

Window managers are responsible for what is generally called the "style" of a GUI, and most managers offer a range of configurable choices. Linux users even have a range of choices for a window manager, with popular choices including KDE and Gnome.

![The user interface acts as an intermediary between users and the operating system’s kernel](images/kernel-vs-userinterface.png)

#### Kernel

In contrast to an operating system’s user interface, the internal part of an operating system is called the **kernel**.

An operating system’s kernel contains those software components that perform the very basic functions required by the computer installation.

**-- File Manager --**

One such unit is the **file manager**, whose job is to coordinate the use of the machine’s mass storage facilities.

The file manager maintains records of all the files stored in mass storage

- including where each file is located
- which users are allowed to access the various files
- which portions of mass storage are available for new files or extensions to existing files.

These records are kept on the **individual storage medium** containing the related files so that each time the medium is **placed on-line**, the file manager can retrieve them and thus know what is stored on that particular medium.

An individual storage medium means one specific device or object used to store data.

**Example:**

Imagine you have two USB flash drives:

- **USB A** contains your school documents.
- **USB B** contains your photos.
  Each USB drive has its own files and information about where those files are stored.

When you plug in **USB A** (**putting it online** or making it available to the computer), the file manager can read its records to identify the files stored on it.

---

For the convenience of the machine’s users, most file managers allow files to be grouped into a bundle called a **directory** or **folder**.

A chain of directories within directories is called a **directory path**.

Any access to a file by other software units is obtained at the discretion of the file manager.

- The procedure begins by requesting that the file manager grant access to the file through a procedure known as **opening the file**.
- If the file manager approves the requested access, it provides the information needed to find and to manipulate the file.

**-- Device Drivers --**

Another component of the kernel consists of a collection of **device drivers**.

Which are the **software units that communicate with the controllers** (or at times, directly with peripheral devices) to carry out operations on the peripheral devices attached to the machine.

Each device driver is **uniquely designed for its particular type of device** (such as a printer, disk drive, or monitor) and **translates generic requests** into the more technical steps required by the device assigned to that driver.

**The device driver converts that general request into the specific commands needed by that particular device.**

**For example:**

A device driver for a printer contains the software for reading and decoding that particular printer’s status word as well as all the other handshaking details.

Other software components **do not** have to deal with those technicalities, they can merely **rely on the device driver software** to print the file, and let the device driver take care of the details.

---

In this manner, the design of the other software units can be **independent of the unique characteristics of particular devices**. The result is a **generic operating system** that **can be customized for particular peripheral devices** by merely installing the appropriate device drivers.

**-- Memory Manager --**

The **memory manager**, which is charged with the task of **coordinating the machine’s use of main memory**.

Such duties are **minimal** in an environment in which a computer is asked to perform only **one task at a time**.

- In these cases, the program for performing the current task is placed at a predetermined location in main memory, executed, and then replaced by the program for performing the next task.

In **multiuser or multitasking environments** in which the computer is asked to address many needs at the same time, the duties of the memory manager are **extensive**.

- many programs and blocks of data must reside in main memory concurrently
- the memory manager must find and assign memory space for these needs
- ensure that the actions of each program are restricted to the program’s allotted space.

As the needs of different activities come and go, the memory manager must **keep track of those memory areas no longer occupied**.

**Paging and Virtual Memory**

The task of the memory manager is complicated further when **the total main memory space required exceeds the space actually available in the computer**.

In this case, the memory manager may create the illusion of additional memory space by **rotating programs and data back and forth between main memory and mass storage**. This technique is called **paging**.

**For example suppose:**

A main memory of **8GB is required** but the computer **only has 4GB**.

1. the memory manager reserves 4GB of storage space on a magnetic disk
2. it records the bit patterns that would be stored in main memory
3. This data is divided into uniformly sized units called **pages** (typically a few KB in size)
4. the memory manager **shuffles these pages back and forth between main memory and mass storage** so that the **pages that are needed** at any given time are actually **present in the 4GB of main memory**

The result is that the computer is able to function as though it actually had 8GB of main memory. This large "fictional" memory space created by paging is called **virtual memory**.

**-- Scheduler and Dispatcher --**

Two additional components within the kernel of an operating system are the **scheduler** and **dispatcher**.

In a multiprogramming system, the scheduler determines which activities are to be considered for execution, and the dispatcher controls the allocation of time to these activities.

Think of the scheduler and dispatcher as two people organizing who gets to use the CPU.

- **Scheduler**: Chooses who gets a turn. It decides which program or process should run next.
- **Dispatcher**: Gives the chosen process (program that is currently running) the CPU. It switches the CPU to that process so it can start or continue running.

Simple example:

Imagine three students waiting to speak, but there is only one microphone (the CPU).

- Scheduler: Decides which student speaks next.
- Dispatcher: Gives the microphone to that student.

### Getting It Started

**-- Booting and ROM --**

Getting the operating system started is accomplished through a procedure known as **boot strapping** (often shortened to **booting**), that is performed by a computer each time it is turned on.

It is this procedure that **transfers the operating system from mass storage** (where it is permanently stored) **into main memory** (which is essentially empty when the machine is first turned on).

A CPU is designed so that its program counter starts with a particular predetermined address each time the CPU is turned on. It is at this location that the CPU expects to find the beginning of the program to be executed.

Conceptually, then, all that is needed is to store the operating system at this location, but the memory loses the data stored in it when the computer is turned off. Thus, the contents of main memory must be replenished each time the computer is restarted.

We need a program (preferably the operating system) to be present in main memory when the computer is first turned on, but the computer's volatile memory is erased each time the machine is turned off.

To resolve this dilemma, a small portion of a computer’s main memory where the CPU expects to find its initial program is **constructed from special nonvolatile memory cells**. Such memory is known as **read-only memory (ROM)** because its contents can be read but not altered.

```
As an analogy, you can think of storing bit patterns in ROM as blowing tiny fuses
- some blown open (ones)
- some blown closed (zeros)

Although the technology used is more advanced.
More precisely, most ROM in today’s PCs is constructed with flash memory technology.
Which means that it is not strictly ROM because it can be altered under special circumstances.
```

**-- Boot Loader --**

In a general-purpose computer, a program called the **boot loader** is permanently stored in the machine’s ROM.

This is the program that is initially executed when the machine is turned on.

The instructions in the boot loader direct the CPU to **transfer the operating system from a predetermined location into the volatile area of main memory**.

![The booting process](images/the-booting-process.png)

Modern boot loaders can copy an operating system into main memory from a variety of locations.

For example:

1. in embedded systems, such as smartphones, the operating system is copied from special flash (nonvolatile).
2. in the case of small workstations at large companies or universities, the operating system may be copied from a distant machine over a network.

Once the operating system has been placed in main memory, the boot loader directs the CPU to execute a jump instruction to that area of memory.

At this point, **the operating system takes over** and **begins controlling the machine’s activities**. The overall process of executing the boot loader and thus starting the operating system is called **booting** the computer.

**-- Firmware --**

In addition to the boot loader, a **PC’s ROM contains a collection of software routines for performing fundamental input/output activities** such as receiving information from the keyboard, displaying messages on the computer screen, and reading data from mass storage.

Being stored in nonvolatile memory such as **FlashROM**, this software is **not immutably etched into the silicon of the machine—the hardware**—**but is also not as readily changeable** as the rest of the programs in mass storage—the software.

The term **firmware** was coined to describe this middle ground.

Firmware routines can be used by the boot loader to perform I/O activities before the operating system becomes functional.

For example, they are used to communicate with the computer user before the boot process actually begins and to report errors during booting.

Widely used firmware systems include the **BIOS (Basic Input/Output System)** long used in PCs, the newer **EFI (Extensible Firmware Interface)**, Sun’s Open Firmware (now a product of Oracle), and the **CFE (Common Firmware Environment)** used in many embedded devices.

- **Firmware:** Software stored in nonvolatile memory that controls basic hardware functions and helps the computer start up. It remains stored when the computer is turned off.
- **BIOS (Basic Input/Output System):** Older type of firmware that initializes hardware and starts the boot process.
- **UEFI (Unified Extensible Firmware Interface):** Modern replacement for BIOS that performs the same basic role but supports newer features and hardware.
- BIOS and UEFI help initialize the computer's hardware and find and start the operating system.
- **Why not store the entire OS in ROM?**
  - Operating systems are large, so storing them in ROM is inefficient with current technology.
  - Small embedded systems can store their entire OS in nonvolatile memory because their operating systems are much smaller.
- **Why use mass storage (e.g., SSDs) for the OS?**
  - Mass storage provides large storage capacity at a reasonable cost.
  - Operating systems require frequent updates for security, bug fixes, and support for new hardware and device drivers.
  - Mass storage makes it practical to store and replace large amounts of OS data during updates.
- **Firmware updates:** Firmware can also be updated to fix bugs, improve security, or support hardware. Modern BIOS/UEFI firmware is usually stored in rewritable flash memory rather than traditional, unchangeable ROM.

**Remember:** Firmware (BIOS/UEFI) helps the computer start; the OS stored on an SSD manages the computer and runs its programs.

**-- Final notes --**

**Understanding the boot process** as well as **the distinctions between an operating system, utility software, and application software** allows us to comprehend **the overall methodology** under which most general-purpose computer systems operate.

When such a machine is first turned on, the boot loader loads and activates the operating system

The user then makes requests to the operating system regarding the utility or application programs to be executed.

As each utility or application is terminated, the user is put back in touch with the operating system, at which time the user can make additional requests.

## Coordinating the Machine's Activities

### The Concept of a Process

The activity of executing a program under the control of the operating system is known as a **process**.

Associated with a process is the current status of the activity, called the **process state**.

This state includes the current position in the program being executed (the value of the program counter) as well as the values in the other CPU registers and the associated memory cells.

Typical time-sharing/multitasking computers are running many processes, all competing for the computer’s resources.

It is the task of the operating system to manage these processes so that:

- each process has the resources (peripheral devices, space in main memory, access to files, and access to a CPU) that it needs
- independent processes do not interfere with one another
- and that processes that need to exchange information are able to do so

### Process Administration

The tasks associated with coordinating the execution of processes are handled by the **scheduler** and **dispatcher** within the operating system’s kernel.

**-- Scheduler --**

The scheduler:

- maintains a record of the processes present in the computer system
- introduces new processes to this pool, and removes completed processes from the pool

Thus, when a user requests the execution of an application, it is the scheduler that adds the execution of that application to the pool of current processes.

**Process Table**

To keep track of all the processes, the scheduler maintains a block of information in main memory called the **process table**.

Each time the execution of a program is requested, the scheduler creates a new entry for that process in the process table.

This entry contains such information as:

- the **memory area assigned to the process** (obtained from the memory manager)
- the **priority** of the process
- whether the process is **ready** or **waiting**.

A process is **ready** if it is in a state in which its progress can continue

A process is **waiting** if its progress is currently delayed until some external event occurs

- such as the completion of a mass storage operation, the pressing of a key at the keyboard, or the arrival of a message from another process.

**-- Dispatcher --**

The dispatcher is the component of the kernel that **oversees the execution of the scheduled processes**.

In a time-sharing/multitasking system, this task is accomplished by **multiprogramming**; that is, dividing time into short segments, each called a **time slice** (typically measured in milliseconds or microseconds), and then switching the CPU’s attention among the processes as each is allowed to execute for one time slice.

The procedure of changing from one process to another is called a **process switch** (or a **context switch**).

Each time the dispatcher awards a time slice to a process, it initiates a timer circuit that will indicate the end of the slice by generating a signal called an **interrupt**.

The CPU reacts to this interrupt signal in much the same way that **you** react when interrupted from a task.

- You stop what you are doing
- record where you are in the task (so that you will be able to return at a later time)
- take care of the interrupting entity.

**When the CPU receives an interrupt signal:**

- it completes its current machine cycle
- saves its position in the current process
- begins executing a program, called an **interrupt handler**, which is stored at a predetermined location in main memory.

This interrupt handler is a part of the dispatcher, and it describes how the dispatcher should respond to the interrupt signal.

The effect of the interrupt signal is to **preempt*** the current process and transfer control back to the dispatcher.

**preempt*** - take action in order to prevent (an anticipated event) from happening; forestall.

**At this point**

- the dispatcher **selects the process** from the process table that has the **highest priority** among the **ready processes** (as determined by the scheduler)
- **restarts** the timer circuit, and allows the selected process to begin its time slice.

![Multiprogramming between process A and process B](images/multiprogramming-between-processes.png)

CPUs designed for multiprogramming systems incorporate the task of saving this information as part of the CPU’s reaction to the interrupt signal.

These CPUs also tend to have machine-language instructions for reloading a previously saved state.

**-- Final notes --**

The use of multiprogramming has been found to increase the overall efficiency of a machine, which is somewhat counterintuitive since the shuffling of processes required by multiprogramming introduces an overhead.

However, without multiprogramming, each process runs to completion before the next process begins.

Meaning the time that a process is waiting for peripheral devices to complete tasks or for a user to make the next request is wasted.

Multiprogramming allows this lost time to be given to another process.

**For example:**

If a process executes an I/O request, such as a request to retrieve data from a magnetic disk:

- The scheduler will update the process table to reflect that the process is waiting for an external event.
- In turn, the dispatcher will cease to award time slices to that process.
- Later (perhaps several hundred milliseconds), when the I/O request has been completed, the scheduler will update the process table to show that the process is ready.
- Thus that process will again compete for time slices.

In short, progress on other tasks will be made while the I/O request is being performed, and thus the entire collection of tasks will be completed in less time than if executed in a sequential manner.

## Handling Competition Among Processes

### Semaphores

#### Resource Allocation

An operating system (OS) allocates machine resources to processes, including:

- **File manager:** Allocates file access and storage space.
- **Memory manager:** Allocates memory.
- **Scheduler:** Allocates space in the process table.
- **Dispatcher:** Allocates CPU time slices.

**Machine resources:** The hardware and system capabilities that processes need to use, including peripheral devices (e.g., printers), memory, storage, and CPU time.

Resource allocation must be carefully managed to prevent conflicts and system malfunctions.

#### The Problem with Simple Flags

A **flag** is a bit in memory used to track whether a resource is available:

- **Clear (0):** Resource is available.
- **Set (1):** Resource is allocated.

A simple flag system can fail if checking and setting the flag requires multiple instructions. A process might check that a resource is available, get interrupted before setting the flag, and allow another process to access the same resource.

This can result in **two processes accessing the same resource simultaneously**, causing incorrect behavior.

#### Atomic Operations

The solution is to make checking and setting the flag an **atomic operation** — an operation that cannot be interrupted halfway through.

Two approaches are:

- **Disable/enable interrupts:** Prevent interrupts during the flag-checking routine, then re-enable them afterward.
- **Test-and-set instruction:** An atomic machine instruction that reads a flag's value and sets it in one indivisible operation.

#### Semaphore

A **semaphore** is a synchronization mechanism used to control access to shared resources and prevent conflicting operations.

For a binary semaphore:

- `0` (clear): Resource is available.
- `1` (set): Resource is occupied.

A process must acquire the semaphore before accessing the protected resource and release it when finished. If the semaphore is already set, the process must wait.

#### Critical Region

A **critical region** (or critical section) is a sequence of instructions that should be executed by only one process at a time when accessing a shared resource.

#### Mutual Exclusion

**Mutual exclusion** is the requirement that only one process at a time can execute a protected critical region.

A semaphore enforces mutual exclusion by ensuring that:

1. A process checks and acquires the semaphore atomically.
2. The process enters the critical region.
3. The process exits the critical region and releases the semaphore.
4. Other waiting processes can then acquire the semaphore.

#### Key Takeaway

Semaphores prevent multiple processes from simultaneously accessing shared resources. Their correct implementation requires atomic operations to ensure that checking and acquiring a resource cannot be interrupted, preventing race conditions.

A **race condition** occurs when multiple processes access shared data or resources concurrently, and the result depends on the order or timing of their execution.

**Example**: Two processes check whether a printer is available before either sets the flag. Both see that it is available and attempt to use it simultaneously.

### Deadlock

#### Deadlock

A **deadlock** is a condition in which two or more processes are blocked from progressing because each is waiting for a resource allocated to another process.

**Examples:**

- **Printer and DVD player:** Process A holds the printer and waits for the DVD player, while Process B holds the DVD player and waits for the printer.
- **Full process table (forking):** If no space remains in the process table and every process must create another process before completing, no process can continue.

In UNIX, **forking** means creating a new process, processes are allowed to create new processes. If the process table is full and every process must create another process before completing its task, no process can continue, resulting in a deadlock.

Deadlocks can severely degrade system performance.

#### Conditions for Deadlock

Deadlock can occur only when all three of the following conditions are satisfied:

1. **Competition for nonshareable resources:** Multiple processes compete for resources that cannot be used by multiple processes simultaneously.
2. **Partial resource allocation:** Processes hold some resources while requesting additional resources.
3. **No forced resource retrieval:** Once a resource has been allocated, it cannot be forcibly taken away from the process holding it.

To eliminate the possibility of deadlock, an operating system can prevent any one of these three conditions from occurring.

#### Deadlock Detection and Correction

**Deadlock detection and correction** schemes do not attempt to prevent deadlocks. Instead, they detect deadlocks when they occur and correct them by forcibly retrieving allocated resources.

For example, if a full process table causes a deadlock, the operating system or an administrator can **kill** some processes to free process table space, allowing the remaining processes to continue.

This approach is suitable when deadlocks are considered sufficiently unlikely that prevention is not worth the effort.

#### Deadlock Avoidance

**Deadlock avoidance** schemes attack one of the first two deadlock conditions to prevent deadlocks.

Two approaches are:

- **Request all resources at once:** Require each process to request all the resources it needs before beginning. This prevents processes from holding some resources while waiting for additional ones.
- **Make nonshareable resources appear shareable:** Use techniques that allow multiple processes to access a resource without directly competing for it.

#### Spooling

**Spooling (Simultaneous Peripheral Operations On-Line)** is a technique that stores output data in mass storage so it can be sent to a peripheral device, such as a printer, later when the device is available.

**How it works:**

1. A process requests access to the printer.
2. The operating system stores the process's output in mass storage instead of sending it directly to the printer.
3. The process can continue without waiting for the physical printer.
4. When the printer becomes available, the operating system sends the stored output to it.

Spooling makes a nonshareable resource appear shareable by allowing multiple processes to submit output without directly competing for the printer at the same time.

#### Sharing Files Between Processes

A file manager can control access to shared files according to how processes use them:

- **Multiple readers:** Several processes can read the same file simultaneously.
- **Single writer:** Only one process can write to a file at a time to prevent conflicting modifications.
- **Separate file sections:** Different processes can modify different parts of a file concurrently.

The operating system must manage potential conflicts, such as ensuring that processes with read access are appropriately notified when a file is modified.

#### Key Takeaway

Deadlocks occur when processes wait indefinitely for resources held by one another. Operating systems can address them through **deadlock detection and correction**, or by preventing at least one of the conditions required for deadlock. Techniques such as **spooling** and controlled file access help manage shared resources efficiently.

```
Python and Operating Systems

When a Python script is executed by a user, the operating system launches a new process to run the script.
Such scripts are often applications, although they can also be considered utility software if they extend or customize the capabilities of the system.

Python scripts interact with components of the operating system to accomplish their work, such as the file manager for reading and writing files, or the GUI or shell for providing user interactions.

The Python module “os” provides a variety of predefined, system-agnostic functions for accessing common operating system features, such as forking new Python processes, or executing other utility or application programs.
```

```
Multi-Core Operating Systems

Traditional time-sharing/multitasking systems give the illusion of executing many processes at once by switching rapidly between time slices faster than a human can perceive.
Modern systems continue to multitask in this way, but in addition, the latest multi-core CPUs are genuinely capable of running two, four, or many more processes simultaneously.

Unlike a group of single-core computers working together, a multi-core machine contains multiple independent processors (in this case called cores) that share the computer’s peripherals, memory, and other resources.

For a multi-core operating system, this means that the dispatcher and scheduler must consider which processes to execute on each core.
With different processes running on different cores, handling competition among processes becomes more challenging because disabling interrupts on all cores whenever one needs to enter a critical region would be highly inefficient.

Computer science has many active research areas related to building operating system mechanisms better suited to the new multi-core world.
```

## Security

### Operating System Security

An **operating system (OS)** plays a vital role in maintaining computer security by protecting system resources, preventing unauthorized access, and ensuring reliable operation.

Security also includes **reliability**: a dependable OS must prevent software defects from causing data loss or system failures (crashes). For example:

- A file manager defect that causes part of a file to be lost compromises security.
- A dispatcher defect that crashes the system and causes unsaved work to be lost compromises security.

Developing reliable software is part of **software engineering**, which focuses on the methods used to build dependable software.

Operating system security involves protecting against both **external attacks** and **internal attacks**.

### Attacks from the Outside

#### User Accounts and Authentication

An OS protects computer resources from unauthorized users by establishing **user accounts**.

A user account is a record maintained by the OS containing information such as:

- **Username:** Identifies the user.
- **Password:** Helps verify the user's identity.
- **Privileges:** Define which actions and resources the user is allowed to access.

During **login**, the user establishes contact with the OS and provides the required credentials. The OS uses the account information to control access to the system.

#### Super User / Administrator

The **super user** (also called the **administrator**) has highly privileged access to the OS.

An administrator can:

- Create and manage user accounts.
- Change system settings.
- Modify critical software packages.
- Adjust the privileges granted to other users.
- Monitor system activity and perform maintenance.

Because administrators can make critical changes to a system, their accounts and passwords must be carefully protected.

#### Auditing Software

**Auditing software** records and analyzes activities within a computer system to detect suspicious or unauthorized behavior.

It can help identify:

- Repeated failed login attempts, which may indicate attempts to guess a password.
- Unusual activity within a user account, which may indicate that someone else has gained access.
- Suspicious software or activities that may threaten system security.

#### Sniffing Software

**Sniffing software** is software that records activities on a computer and later reports them to an intruder.

One example is a **fake login program** that imitates the operating system's login procedure. Users may believe they are logging in normally, but they are actually giving their usernames and passwords to an impostor.

#### User Carelessness

Users themselves can create significant security risks by:

- Choosing easy-to-guess passwords, such as names or dates.
- Sharing passwords with others.
- Failing to change passwords when required by security policies.
- Moving storage devices between computers where they may be exposed to damage or threats.
- Installing unapproved software that may compromise security.

Organizations often establish and enforce **security policies** that define users' responsibilities and the requirements for protecting computer systems.

### Attacks from Within

#### Unauthorized Access to Resources

After gaining access to a system, an intruder—or an authorized user with malicious intent—may try to access information or introduce destructive software.

An intruder using a regular user account may attempt to bypass the privileges assigned to that account. For example:

- **Memory manager attack:** Attempting to access memory outside the process's assigned area.
- **File manager attack:** Attempting to access files that the user is not authorized to retrieve.

The OS and CPU must work together to prevent processes from exceeding their permissions.

#### Memory Protection

Each process must be restricted to the area of main memory assigned to it by the memory manager.

Without memory protection, a process could access or modify the memory used by other processes, potentially even erasing the OS from memory.

To prevent this, CPUs designed for multiprogramming systems can use **special-purpose registers** to store the lower and upper limits of a process's assigned memory area.

**Remember**: Multiprogramming system: An operating system that keeps multiple processes in memory and switches the CPU between them so they can share processing time.

During execution:

1. The CPU checks each memory reference against the stored limits.
2. If the reference is within the permitted range, execution can continue.
3. If the reference falls outside the permitted range, the CPU generates an interrupt and transfers control to the OS.
4. The OS can then take appropriate action.

However, this mechanism alone is insufficient: a process must not be allowed to modify the memory limit registers itself, since it could otherwise expand its permitted memory area.

**How are memory limits changed?**

A process cannot change its own memory limits. Instead:

1. The process requests more memory from the operating system.
2. The memory manager checks whether sufficient memory is available and allocates it if possible.
3. The OS updates the special-purpose registers using privileged instructions while running in privileged mode.

### Privileged and Nonprivileged Modes

To protect critical system operations, CPUs for multiprogramming systems support two privilege levels:

#### Privileged Mode

In **privileged mode**, the CPU can execute all instructions in its machine language, including instructions that control critical system resources.

This mode is used by the OS to perform operations that must not be freely available to ordinary processes.

#### Nonprivileged Mode

In **nonprivileged mode**, the CPU can execute only a restricted set of instructions.

Ordinary processes run in this mode, preventing them from directly performing certain sensitive operations.

#### Privileged Instructions

**Privileged instructions** are machine instructions that can only be executed in privileged mode.

Examples include instructions that:

- Modify memory limit registers.
- Change the CPU's current privilege mode.

If a process attempts to execute a privileged instruction while the CPU is in nonprivileged mode:

1. The CPU generates an interrupt.
2. Control is transferred to an interrupt handler within the OS.
3. The CPU switches to privileged mode so the OS can handle the situation.

#### How the OS Uses Privilege Levels

The process works as follows:

1. When the computer starts, the CPU begins in privileged mode.
2. The OS starts during the boot process and can execute privileged instructions.
3. When the OS allows a process to run for a time slice, it switches the CPU to nonprivileged mode.
4. If the process attempts a privileged operation, the CPU generates an interrupt and transfers control back to the OS.
5. The OS handles the event and maintains control over sensitive operations.

This separation prevents ordinary processes from directly controlling critical system functions.

### Why Privilege Control Matters

Incorrect privilege-level controls can allow processes to compromise the entire system.

Examples include:

- **Timer manipulation:** If a process can modify the timer controlling time slices, it may extend its execution time and prevent other processes from receiving their fair share of CPU time.
- **Direct peripheral access:** If a process can access peripheral devices without OS supervision, it may bypass the file manager and access files improperly.
- **Unauthorized memory access:** If a process can access memory outside its assigned area, it may read or modify data belonging to other processes.

Therefore, correct privilege control is essential for protecting system resources and maintaining system integrity. Operating systems and CPU designs must work together to prevent both malicious attacks and accidental programming errors.

### Key Takeaway

Operating system security depends on protecting resources, controlling user privileges, detecting suspicious activities, and restricting what processes can do. **Memory protection, privileged instructions, and privilege levels** help ensure that ordinary processes cannot interfere with the OS or other processes. Even a single flaw in these mechanisms can compromise the entire system.

## Operation System Diagramms

### Software Classification Diagram

<!-- ![Software Classification Diagram](diagrams/pngs/software-classification.png) -->

<img src="diagrams/svgs/software-classification.svg" height=400 width=1000>

### Operating System Architecture Diagram

<!-- ![Operating System Architecture Diagram](diagrams/pngs/os-architecture.png) -->

<img src="diagrams/svgs/os-architecture.svg" height=500 width=1000>

### Boot Process Diagram

<!-- ![Boot Process Diagram](diagrams/pngs/boot-process.png){height=90%} -->

<img src="diagrams/svgs/boot-process-lr.svg" height=300 width=1000>

### Process Scheduling Diagram

<!-- ![Process Scheduling Diagram](diagrams/pngs/process-scheduling.png) -->

<img src="diagrams/svgs/process-scheduling.svg" height=500 width=1000>

### Interrupt and Context Switch Diagram

<!-- ![Interrupt and Context Switch Diagram](diagrams/pngs/interrupt-context-switch.png) -->

<img src="diagrams/svgs/interrupt-context-switch.svg" height=500 width=1000>

<!-- ![Process Switch](images/process-switch.png) -->

<img src="images/process-switch.png" height=500 width=1000>

### Paging and Virtual Memory Diagram

<!-- ![Paging and Virtual Memory Diagram](diagrams/pngs/paging-virtual-memory.png){height=90%} -->

<img src="diagrams/svgs/paging-virtual-memory.svg" height=600 width=600>

### FIFO Scheduler

<img src="images/fifo-scheduler.png" height=400>

### The Round Robin Scheduler

<img src="images/the-round-robin-scheduler.png" height=600>

### Priority-based Round Robin Scheduler

<img src="images/priority-round-robin.png" height=600>

# Networking and the Internet

## Network Classifications and Topology

![Network Classifications](./images/network-classification.png)

![Network Topology](./images/network-class-topology.png)

![Combining Networks](./images/combining-networks.png)

![Combining Networks 2](./images/combining-networks2.png)

## Network Protocols

![Network Protocols](./images/protocols.png)

![CSMA/CD](./images/csma-cd.png)

![CSMA/CA](./images/csma-ca.png)

## Methods of Process Communication

![Methods of Process Communication](./images/methods-of-process-comm.png)

## Distributed Systems

![Distributed Systems](./images/distributed-systems.png)

## Internet Architecture

![Internet Architecture](./images/internet-arch.png)

## IP Addressing

### IP Address

![IP Addressing](./images/ip-addressing.png)

### Domains

![Domains](./images/domains.png)

### DNS

![DNS](./images/dns.png)

## ICANN

![ICANN](./images/icann.png)

## IP Address Classes

![IP Address Classes](./images/ip-address-classes.png)

![CIDR](./images/CIDR.png)

![IPv4 limit](./images/ipv4-limit.png)

![Private Addresses](./images/private-addresses.png)

## NAT

![NAT](./images/NAT.png)

## World Wide Web

### WWW

![World Wide Web](./images/www.png)

### URL

![Typical URL](./images/typical-url.png)

### XML

![XML](./images/XML.png)

### Client- and server-side activities

![Client vs Server side activities](./images/client-vs-server.png)

### Tools

![CLI tools networking](./images/tools-networking.png)

## Subnetting

![Subnetting](./images/subnetting.png)

## Internet Protocols

### Layers

![Internet Protocols](./images/internet-protocols.png)

![Layered Protocol Stack](./images/layered-protocol-stack.png)

![Internet Software Layers](./images/internet-software-layers.png)

### Following a message through the Internet

![Following a message](./images/following-a-message.png)

![Encapsulation](./images/encapsulation-message.png)

### Ports

![Ports](./images/port-numbers.png)

### TCP/IP Protocol Suite

![TCP/IP Protocol Suite](./images/tcp-ip-protocol-suite.png)

![TCP vs UDP](./images/tcp-vs-udp.png)

### Sockets

![Sockets](./images/sockets.png)

![Sockets 2](./images/sockets2.png)

![Client Server App using TCP](./images/client-server-app-tcp.png)

### QUIC Protocol

![QUIC Protocol](./images/QUIC-protocol.png)

# Cybersecurity

## Malware

![Malware](./images/malware.png)

## Security Mechanisms

![Security Mechanisms](./images/security-mechanisms.png)

## Cryptography

![Cryptography](./images/cryptography.png)

# Algorithms

![Definition of algorithm](./images/def-algo.png)

## The Euclidean Algorithm

![Euclidean Algo](./images/euclidean-algo.png)

# Other

## Useful tools

**xxd** - can be used to dump the binary contents of a file to your terminal (included on macOS and Linux)

```bash
xxd <file>
```

**See information about your CPU**

```bash
# On Linux
lscpu
```

```bash
# On Mac

# CPU architecture
uname -m

# CPU model / chip
sysctl -n machdep.cpu.brand_string

# Number of logical CPUs
sysctl -n hw.logicalcpu

# Number of physical CPU cores
sysctl -n hw.physicalcpu

# Detailed hardware information
system_profiler SPHardwareDataType

# CPU and system architecture details
sysctl -a | grep -E 'machdep.cpu|hw.ncpu'
```

CPU info:

[Online Logic Gate Simulator](https://lgsim.io/app.html)

[Vole Emulator](https://brookshear.jfagerberg.me/#)

## Images

![Allowed exam aids](images/allowed-exam-aids.png)

![The role of algorithms](images/the-role-of-algorithms.png)

![Mock exam info](images/mock-allowed-aids.png)

![Observer](./images/observer-exam.png)

# Exam Q&A

## Operating Systems

### Describe batch processing and interactive processing systems

Batch processing runs submitted jobs in groups with little or no user interaction while they run. Interactive processing lets users provide input to a running program and receive responses as they work.

### Describe the main components of an operating system

The user interface communicates with users. The kernel handles core operations and includes the file manager, device drivers, memory manager, scheduler, and dispatcher.

### Describe programs, jobs, and processes

A program is a set of instructions. A job is a task, a unit of work submitted to the computer for processing; “unit of work” means one identifiable task the system can queue and handle as a whole, often consisting of a program, its input data, and any execution requirements. A process is a program currently executing under the OS, together with its current state.

### Describe how an operating system schedules processes

The scheduler tracks processes and selects a ready process, often by priority. The dispatcher gives it a time slice. Timer interrupts let the dispatcher save its state and switch to another process.

### What is an operating system, and how does it differ from application software?

An operating system controls the computer’s overall operation and provides the infrastructure applications use. Application software performs specific tasks for users.

### What is the difference between a shell and a graphical user interface?

A shell communicates through text. A graphical user interface communicates visually; its window manager assigns screen areas to applications and routes mouse actions.

### What does the file manager do?

It tracks files, their locations, access permissions, and available storage. It grants applications access when they open files.

### What is a device driver?

It translates general requests into device-specific commands and communicates with the device’s controller.

### What are paging and virtual memory?

Paging moves fixed-size pages between main memory and mass storage. Virtual memory is the larger memory space this makes the computer appear to have.

### What happens during booting?

The boot loader runs from nonvolatile memory and loads the operating system into main memory. The OS then takes control; firmware provides basic hardware and input/output routines during startup.

### What is the difference between a ready process and a waiting process?

A ready process can continue running. A waiting process is paused until an event occurs, such as an input/output operation finishing.

### What is a context switch, and what role does an interrupt play?

A context switch changes the CPU from one process to another. A timer interrupt returns control to the dispatcher, which saves the current process state and selects another ready process.

### What is a semaphore, and how does it support mutual exclusion?

A semaphore controls access to a shared resource. A process acquires it before entering a critical region and releases it afterward, ensuring only one process uses the region at a time. Acquisition must be atomic to prevent race conditions.

### What is a deadlock, and how can an operating system address it?

A deadlock occurs when processes wait indefinitely for resources held by one another. The OS can detect and correct deadlocks or prevent one of their required conditions. Spooling can queue printer output on storage so processes do not compete for the printer directly.

### How does an operating system protect memory and critical operations?

The CPU checks each process’s memory references against its assigned limits. Processes run in nonprivileged mode, while only the OS can execute privileged instructions; invalid access causes an interrupt.

### How can an operating system help protect a system from unauthorized access?

The OS uses user accounts and privileges to control access. Auditing software can record activity, and memory protection and privilege levels restrict what processes can do.

### How does a multi-core system change process scheduling?

The scheduler and dispatcher must choose which processes run on each core. Cores can run processes simultaneously, making coordination over shared resources more challenging.

## Quick tips

To convert integers represented in two's complement (works both ways):

```
+5   00000101
     ↓ invert
     11111010
     ↓ add 1
-5   11111011
```

```
-5   11111011
     ↓ invert
     00000100
     ↓ add 1
+5   00000101
```

> [!IMPORTANT]
> the most negative value in a fixed-width range is a special overflow case!
