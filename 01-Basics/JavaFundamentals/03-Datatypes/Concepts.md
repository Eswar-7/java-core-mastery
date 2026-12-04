# Java Data Types

## 1. What are Data Types in Java?

**Definition:**

A Data Type specifies the type of value a variable can store. It determines the amount of memory required, the range of values that can be stored, and the operations that can be performed on that value.

In Java, every variable must be declared with a data type before it can be used.

**Example:**

```java
int age = 22;
float height = 179.5f;
char grade = 'A';
boolean isPassed = true;
```

Here:
- `int` stores integer values.
- `float` stores decimal values.
- `char` stores a single character.
- `boolean` stores true or false.

## 2. Classification of Data Types in Java

Java Data Types are classified into two main categories:

1. Primitive Data Types
2. Non-Primitive (Reference) Data Types

### A. Primitive Data Types

**Definition:**

Primitive Data Types are the fundamental built-in data types in Java that store simple values directly as values rather than references to objects.

Java provides 8 primitive data types.

They are classified into four categories:

| Category | Data Types |
|---|---|
| Integer | byte, short, int, long |
| Floating Point | float, double |
| Character | char |
| Boolean | boolean |

### B. Non-Primitive Data Types

**Definition:**

Non-Primitive Data Types are data types that represent objects or references to objects. They can have methods and properties.

Examples:
- String
- Arrays
- Classes
- Interfaces
- Objects
- Enums

**Example:**

```java
String name = "Eswar";
int[] numbers = {10, 20, 30};
```

Important: A reference variable holds a reference to an object, not the object itself.

## 3. Integer Data Types

Integer data types are used to store whole numbers without decimal values.

Java provides four integer data types.

### 3.1 byte

**Definition:**

`byte` is an 8-bit signed integer data type used to store small whole numbers.

- Size: 1 byte (8 bits)
- Range: -128 to 127
- Default value (instance variable): 0

Example:

```java
byte age = 22;
byte temperature = -10;
```

### 3.2 short

**Definition:**

`short` is a 16-bit signed integer data type used to store whole numbers within a range larger than byte but smaller than int.

- Size: 2 bytes (16 bits)
- Range: -32,768 to 32,767
- Default value (instance variable): 0

Example:

```java
short year = 2026;
short marks = 30000;
```

### 3.3 int

**Definition:**

`int` is a 32-bit signed integer data type commonly used to store whole numbers in Java.

- Size: 4 bytes (32 bits)
- Range: -2,147,483,648 to 2,147,483,647
- Default value (instance variable): 0

Example:

```java
int salary = 50000;
int population = 1000000;
```

### 3.4 long

**Definition:**

`long` is a 64-bit signed integer data type used to store very large whole numbers that exceed the range of int.

- Size: 8 bytes (64 bits)
- Range: -2^63 to (2^63 - 1)
- Default value (instance variable): 0L

Example:

```java
long population = 8000000000L;
long distance = 9876543210L;
```

Important: Use the `L` suffix when writing a long literal, especially when the value exceeds the int range.

## 4. Floating-Point Data Types

Floating-point data types are used to store numbers containing decimal points.

Java provides two floating-point data types.

### 4.1 float

**Definition:**

`float` is a 32-bit floating-point data type used to store decimal numbers with approximately 6–7 significant decimal digits of precision.

- Size: 4 bytes (32 bits)
- Precision: Approximately 6–7 significant digits
- Default value (instance variable): 0.0f

Example:

```java
float price = 99.5f;
float percentage = 85.75f;
```

Important: A float literal requires the `f` or `F` suffix.

### 4.2 double

**Definition:**

`double` is a 64-bit floating-point data type used to store decimal numbers with approximately 15–16 significant decimal digits of precision.

- Size: 8 bytes (64 bits)
- Precision: Approximately 15–16 significant digits
- Default value (instance variable): 0.0d

Example:

```java
double pi = 3.14159265359;
double salary = 45000.75;
```

Important: Decimal literals are treated as double by default in Java.

## 5. Difference Between float and double

| Feature | float | double |
|---|---|---|
| Size | 4 bytes | 8 bytes |
| Precision | 6–7 digits | 15–16 digits |
| Suffix | f or F | d or D (optional) |
| Default decimal literal | Not default | Default |
| Usage | When lower precision is sufficient | General decimal calculations |

## 6. Memory Representation of Primitive Data Types

Java primitive types have fixed sizes specified by the language.

| Data Type | Size | Bits |
|---|---:|---:|
| byte | 1 byte | 8 |
| short | 2 bytes | 16 |
| int | 4 bytes | 32 |
| long | 8 bytes | 64 |
| float | 4 bytes | 32 |
| double | 8 bytes | 64 |
| char | 2 bytes | 16 |
| boolean | Not precisely specified | JVM-dependent |

Important concepts:

- 1 byte = 8 bits.
- 1 bit represents a binary digit (0 or 1).
- Integer types use signed two's-complement representation.
- float and double follow IEEE 754 floating-point representation.
- char represents a UTF-16 code unit.

## 7. How Java Stores Data in Memory

Java runs on the Java Virtual Machine (JVM).

The JVM manages memory through different runtime memory areas.

Important memory areas:

1. Stack: Stores method call frames, including local variables and intermediate computations.
2. Heap: Stores objects and arrays.
3. Method Area: Stores class-level structures and runtime metadata.

Example:

```java
class Student {
    int age = 22;

    public static void main(String[] args) {
        int marks = 90;
        Student s = new Student();
    }
}
```

Explanation:

- `marks` is a local primitive variable in the main method's stack frame.
- `s` is a local reference variable.
- The Student object is allocated on the heap.
- `age` is an instance field belonging to the Student object.

Important: Java does not guarantee that every primitive variable is physically stored in a particular memory location. JVM implementation and optimization can affect actual storage.

## 8. Default Values of Data Types

Default values are automatically assigned to instance variables and static variables when they are not explicitly initialized.

| Data Type | Default Value |
|---|---|
| byte | 0 |
| short | 0 |
| int | 0 |
| long | 0L |
| float | 0.0f |
| double | 0.0d |
| char | '\u0000' |
| boolean | false |
| Reference | null |

Important: Local variables do not receive automatic default values. They must be initialized before use.

## 9. Important Rules of Data Types

1. Java is a statically typed language.
2. Every variable must have a declared type.
3. Java has exactly 8 primitive data types.
4. String is not a primitive data type.
5. The default type of an integer literal is int.
6. The default type of a decimal literal is double.
7. Use L for long literals and F for float literals.
8. char uses 2 bytes and represents a UTF-16 code unit.
9. boolean can store only true or false.
10. Primitive types cannot directly store null.

## 10. Summary

Java provides 8 primitive data types to store different kinds of values.

- byte, short, int and long: Whole numbers.
- float and double: Decimal numbers.
- char: Single UTF-16 code units.
- boolean: True or false values.

Choosing the correct data type helps write efficient, reliable and understandable Java programs.