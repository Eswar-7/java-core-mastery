# Java Data Types – Interview Questions and Answers

## Level 1 – Basic Questions

### 1. What is a Data Type in Java?

A Data Type specifies what kind of value a variable can store, its memory requirements and the operations supported on that value.

### 2. How many primitive data types are available in Java?

Java provides 8 primitive data types:
byte, short, int, long, float, double, char and boolean.

### 3. What are the two main categories of Java data types?

1. Primitive Data Types
2. Non-Primitive (Reference) Data Types

### 4. What is the size of int in Java?

int occupies 4 bytes or 32 bits.

### 5. What is the size of char in Java?

char occupies 2 bytes or 16 bits.

### 6. Is String a primitive data type?

No. String is a class in Java and is a reference type.

### 7. What is the default data type of an integer literal?

int.

### 8. What is the default data type of a decimal literal?

double.

### 9. Why do we use L with long?

The L suffix explicitly identifies a long literal.

Example:
long population = 8000000000L;

### 10. Why do we use F with float?

Decimal literals are double by default. F identifies the literal as float.

Example:
float price = 99.5F;

## Level 2 – Intermediate Questions

### 11. What is the difference between primitive and non-primitive data types?

Primitive types represent simple values. Reference types represent references to objects or arrays and can have methods and fields.

### 12. Why is boolean size not specified precisely in Java?

The Java language specification does not define a specific storage size for boolean. Its implementation depends on the JVM.

### 13. What is the difference between float and double?

float uses 4 bytes and provides approximately 6–7 significant digits of precision, whereas double uses 8 bytes and provides approximately 15–16 significant digits.

### 14. What is the range of byte?

-128 to 127.

### 15. What is the range of short?

-32,768 to 32,767.

### 16. What is the range of int?

-2,147,483,648 to 2,147,483,647.

### 17. What is the range of long?

-2^63 to (2^63 - 1).

### 18. What is the difference between char and String?

char is a primitive data type that stores one UTF-16 code unit, whereas String is a reference type representing a sequence of characters.

### 19. Can primitive data types store null?

No. Primitive data types cannot store null. Reference variables can store null.

### 20. What is the default value of an instance variable of type boolean?

false.

### 21. What is the default value of a char variable?

The null character '\u0000'.

### 22. Do local variables get default values in Java?

No. Local variables must be initialized before they are read.

### 23. What is a signed data type?

A signed data type can represent both positive and negative values.

Java's integer primitive types are signed.

### 24. How does Java represent negative integers?

Java uses two's-complement representation for byte, short, int and long.

### 25. What is the difference between 0 and 0.0 in Java?

0 is an integer literal of type int, whereas 0.0 is a floating-point literal of type double.

## Level 3 – Advanced and Conceptual Questions

### 26. Why does Java use fixed sizes for primitive data types?

Fixed language-defined sizes provide predictable numeric ranges and consistent behavior across platforms.

### 27. Where are primitive variables stored in Java?

Their storage depends on context. Local variables are associated with stack frames, instance fields belong to objects, and static fields belong to class-level runtime structures. JVM optimizations can change physical storage.

### 28. Where are objects stored in Java?

Objects and arrays are allocated on the heap according to the JVM runtime memory model, although optimizations may eliminate some allocations.

### 29. What is the difference between Stack and Heap memory?

Stack memory manages method execution frames and local execution state. Heap memory is used for object and array allocation.

### 30. What is IEEE 754?

IEEE 754 is a standard for representing and performing arithmetic with floating-point numbers. Java float and double follow this standard.

### 31. Why can float and double produce precision errors?

Many decimal fractions cannot be represented exactly in binary floating-point format. This can produce small rounding differences.

Example:

double result = 0.1 + 0.2;

The result may not be exactly 0.3.

### 32. Which data type should be used for financial calculations?

BigDecimal is generally preferred when precise decimal arithmetic is required.

### 33. Can we use int to store a decimal value?

No. An int cannot directly store a decimal value. A conversion or casting operation is required, which can discard the fractional part.

### 34. What is the difference between a primitive variable and a reference variable?

A primitive variable represents a primitive value. A reference variable holds a reference to an object or array, or null.

### 35. Why is Java called a statically typed language?

Because variable types are checked during compilation, and variables must be declared with a type.

## Level 4 – Output-Based Questions

### 36. What is the output?

int a = 10;
System.out.println(a);

Answer:
10

Explanation: The variable stores an integer value of 10.

### 37. What happens here?

byte a = 127;
a++;

Answer:
The value becomes -128.

Explanation: Java byte arithmetic wraps around when the result exceeds the maximum representable value.

### 38. What is the output?

System.out.println(10 / 3);

Answer:
3

Explanation: Both operands are integers, so integer division discards the fractional part.

### 39. What is the output?

System.out.println(10.0 / 3);

Answer:
Approximately 3.3333333333333335

Explanation: The expression performs floating-point division.

### 40. Will this code compile?

float price = 10.5;

Answer:
No.

Explanation: 10.5 is a double literal. Use:

float price = 10.5f;

### 41. Will this code compile?

long number = 10000000000;

Answer:
No.

Explanation: The integer literal exceeds the int range. Use:

long number = 10000000000L;

### 42. What is the output?

char ch = 'A';
System.out.println((int) ch);

Answer:
65

Explanation: The Unicode value of the character A is 65.

### 43. What is the output?

System.out.println('A' + 1);

Answer:
66

Explanation: During arithmetic, char is promoted to int.

### 44. Will this code compile?

int age;
System.out.println(age);

Answer:
No.

Explanation: Local variables must be initialized before use.

### 45. What is the output?

System.out.println(0.1 + 0.2 == 0.3);

Answer:
false

Explanation: Floating-point values may have binary representation and rounding differences.

## Important Topics to Revise

- 8 Primitive Data Types
- Primitive vs Reference Types
- Memory Sizes and Ranges
- Integer and Floating-Point Representation
- Default Values
- Stack and Heap
- float vs double
- char vs String
- Two's Complement
- IEEE 754
- Integer Overflow
- Floating-Point Precision
- Local Variables vs Instance Variables