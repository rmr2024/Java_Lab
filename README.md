# Java Lab

Introductory Java programs written for a Java programming laboratory course. The programs cover input and output, operators, control flow, loops and the core object-oriented concepts of inheritance, method overriding and polymorphism.

## Programs

### Fundamentals

| File | Topic |
|---|---|
| `Calculator.java`, `Calculator` | Arithmetic on two numbers read from the console |
| `Operators` | Arithmetic operators on console input |
| `Type Casting` | Order calculation with type conversion |
| `Swapping` | Swapping two values |
| `Area of Circle` | Area calculation from user input |
| `LeapYear.java` | Leap-year check |
| `SumOfEvenAndOdd.java` | Separate sums of even and odd numbers |
| `Pattern1.java` | Pyramid pattern with nested loops |
| `ElectricityBill.java`, `PowerBill.java` | Electricity bill from meter readings with slab rates |
| `BestFriend`, `Space Travel`, `Road Map` | Console input and formatted output |

### Object-oriented programming

| File | Topic |
|---|---|
| `Single Inheritance` | Single inheritance |
| `Multi-Level Inheritance` | Multi-level inheritance |
| `Bank` | Method overriding: interest rates of different banks |
| `Passing parameters and overriding` | Parameter passing and method overriding |
| `Main Super Key` | The `super` keyword across a class hierarchy |

Files without the `.java` extension are Java source files.

## Getting started

Requires a JDK (version 8 or later). Each program is a standalone class in the `datatypedemo` package. To compile and run one:

```bash
mkdir -p out
cp LeapYear.java out/
javac -d out out/LeapYear.java
java -cp out datatypedemo.LeapYear
```

For files without an extension, copy them to a `.java` file named after the public class they contain before compiling. The programs can also be imported into an IDE such as Eclipse or IntelliJ IDEA.
