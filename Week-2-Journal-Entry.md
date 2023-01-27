**Data**

Binary-
 this is how computers understand information, Binary contains a string of 1s and 0s, 1=on and 0=off
Bit- 1 digit
Nibble- a string of 4
Bite- a string of 8
You can convert Binary into base 10 by taking each bit in the string right to left and multiplying by 2 with increasing power by one for each digit with the first digit on the right being 2^0.

Hexadecimal- 
Another way computers read data, is instead of 1s and 0s it goes up to 16 1,2,3,4,5,6,7,8,9,A,B,C,D,E,F with ABCDEF being 10,11,12,13,14,15. Hexadecimal represents data and values more compactly than binary does. Uses base 16 when calculating.

Boolean Value- true/false values, uses binary on/off

Floating point numbers- this is how computers handle fractions since binary cannot represent fractions. They are very time-consuming for processors to calculate.

Signed and unsigned numbers- a bit in front of the string of binary that assigns a positive or negative value. 1= negative value, 0= positive value.

ASCII- a 7-bit binary formula that represents a small number of characters ex. $%&*
Unicode- 32-bit formula that identifies 100k characters


**Processors** 

Processor- a special motherboard chip that is responsible for the power of the computer (also called the central processing unit) it executes instructions, performs calculations and coordinates input/output operations.

Bus- electronic lines that transport 1s and 0s of data through the processor (internalized bus) and to outside devices (external bus)

ALUs- arithmetic logic units does all the calculations and comparison logic the computer needs

Cache memory- a type of memory designed to increase the efficiency and speed of the processor as it provides the fastest access to memory that contain data and instructions. If data is not in the cache it would be in the motherboard RAM or hard drive.

Clocking- a signal created by the motherboard that helps control the transfer of data (1s and 0s) it takes the form of a sine graph. A clock cycle is from one point on the sine wave to the next point that is located on the same point on the sine wave later in time. Today data can be sent 4 times every clock cycle.

Graphic processing units (GPU)- Helps video performances on computers, can be bought separately but some computers contain their own called integrated GPU. GPUs can either share part of the motherboard RAM with the rest of the system or have a separate block of memory dedicated for video

Keeping the processor cool is critical to the integrity of the computer it has built-in designs to turn off unused parts or slow down if overworked to prevent overheating. More is required however as many motherboards contain fans and heat sinks.

Chipsets- a collection of chips on the motherboard that works with the processor and allow certain computer features ex. control the maximum amount of motherboard memory, the type of RAM chips, the motherboard’s capacity for two or more CPUs


**Hex Editor Lab**

In this lab we played around with a hex editor and created different files to explore using it. We looked at the hexadecimal data of the file and learned that some file types look different than others like pdf and txt with the data they display. One thing that was confusing was that the text I put into the pdf file I could not find in the hexeditor and im not sure why that is? Also in this lab we looked as signed and unsigned numbers and found out how drastically they can change a binary number if not accounted for. If the digit all the way to the left is a 1 the whole number becomes negative and if it is 0 the number will remain positive.
