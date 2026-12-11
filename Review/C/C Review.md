# C Syntax Review
## Statements

Statements must end with a `;` elsewise the compiler will error out. Statements like most languages are executed one by one in the order in which they are written.

# C Output Review

## Print Text

To output values/print text to the console the `printf` function can be used.

String values in C need to use double quotes.

`printf` will not output a newline at the end of an output string.

## New Lines

In order to output a newline `\n` needs to be used.

Some other escape sequences:
- `\t`: Tab
- `\\`: Backslash
- `\"`: Quote

# C Comments

`//`: Single Line

`/* xxx */`: Multiline comment (`xxx` being the comment)

# C Variables

## Creating Variables

Variables in C must have a declared type. 

Declaring a variable can be down with the following syntax

```
type variableName = value;
```

## Format Specifiers

To print out variables format specifiers must be used.

- `%d`: Will allow for an `int` to be print (decimal?)
- `%f`: Will allow for a `float`
- `%c`: `char`

## C Variable Values

Assigning a new value to a variable will replace the old one. This can also be done across variables like below.

```c
int myNum = 10;
int newNum = 5;

myNum = newNum;

printf("%d", myNum); // Should print `5`
```

This will also work with variables which are not declared with an assigned value.

Variables can be added together with the `+` operator.

To swap variables a temporary variable will need to be introduced.

## C Declaring Multiple Variables

More than one variable of the same type can be declared using a comma-separated list.

```c
int x = 5, y = 6, z = 7;
```

Variables can be assigned the same value, in the example below all will be 50.

```c
int x, y, z;
x = y = z = 50;
```

## Variable Names (Identifier)

All unique names are called identifiers.

Variable Naming Rules:
- Names can contain letters, digits, and underscores
- Names must begin with a letter or underscore.
- Names are case-sensitive
- Names cannot contain whitespaces or special characters
- Reserved words like `int` cannot be used as names.

**Snippet from StackOverflow on Naming**

The most important thing here is consistency. That said, I follow the GTK+ coding convention, which can be summarized as follows:

1. All macros and constants in caps: `MAX_BUFFER_SIZE`, `TRACKING_ID_PREFIX`.
2. Struct names and typedef's in camelcase: `GtkWidget`, `TrackingOrder`.
3. Functions that operate on structs: classic C style: `gtk_widget_show()`, `tracking_order_process()`.
4. Pointers: nothing fancy here: `GtkWidget *foo`, `TrackingOrder *bar`.
5. Global variables: just don't use global variables. They are evil.
6. Functions that are there, but shouldn't be called directly, or have obscure uses, or whatever: one or more underscores at the beginning: `_refrobnicate_data_tables()`, `_destroy_cache()`.

# C Data Types

## Data Types

Basic Data Types:
- `int`: 2/4 bytes
- `float`: 4 bytes
- `double`: 8 bytes
- `char`: 1 byte

Basic Format Specifiers:
- `%d`/`%i`: `int`
- `%f`/`%F`: `float`
- `%lf`: `double`
- `%c`: `char`
- `%s`: Used for strings

## C Character Data Types

`char` is used to store a single character. Characters can be defined using ASCII values being assigned with an integer value.

To store whole words a character array is to be used.

```c
char myText[] = "Hello";
```

## C Numeric Data Types

For most cases if possible and saving space isn't an issue use a double.

Scientific Numbers can be written with scientific notation. This can be done with `e`/`E`. The example below `f1` would be the same as `f2`

```c
float f1 = 35e3
float f2 = 35000
```

## C Decimal Precision

Format specifiers when dealing with floating point numbers can take a decimal after the `%` to specify the amount of digits to be shown after the format specifier.

```c
float myFloat = 3.5;

printf("%.2f\n", myFloat); // Will print `3.50`
```

When the decimal precision is set shorter than the contained value it will round up the value.

## C The `sizeof` Operator

The `sizeof` operator will show the memory size of a given data type. 

Format specifier `%zu` will print an unsigned integer in this case it would be `size_t` type returned from `sizeof`.

## C Extended Types

|Type|Size*|Range (commonly)|Format Specifier|
|---|---|---|---|
|`short int`|2 bytes|-32,768 to 32,767|`%hd`|
|`unsigned int`|2 or 4 bytes|0 to 65,535 (2 bytes)  <br>0 to 4,294,967,295 (4 bytes)|`%u`|
|`long int`|4 or 8 bytes|-2,147,483,648 to 2,147,483,647 (4 bytes)  <br>-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 (8 bytes)|`%ld`|
|`long long int`|8 bytes|-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807|`%lld`|
|`unsigned long int`|4 or 8 bytes|0 to 4,294,967,295 (4 bytes)  <br>0 to 18,446,744,073,709,551,615 (8 bytes)|`%lu`|
|`unsigned long long int`|8 bytes|0 to 18,446,744,073,709,551,615|`%llu`|
|`long double`|8, 12, or 16 bytes|Implementation-dependent, but more precision than `double`|`%Lf`|
# C Type Conversion

Sometimes values need to be converted from one data type to another aka type conversion.

C has two types of type conversion:
- Implicit Conversion (automatically):
    - If you assign an `int` value to a `float` type the compiler will automatically convert it to a `float`. This works in reverse as well but the int will have the floating point value chopped off it would not round.
    - If you did `float x = 5 / 2`, `x` would be `2` because the variables used in the division are not floats.
- Explicit Conversion (manually):
    - This is done by placing the type in parentheses in front of the value. The example from above would be written as `float x = (float) 5 / 2`.

# C Constants

Now that we have seen different types of variables in C variables may only need to be read-only and this is defined with the `const` keyword.

```c
const int MY_NUM = 15;
```

The example above would not allow `myNum` to be reassigned. 

Constants must be declared with an assigned value.

# C Operators

## Arithmetic Operators

| Operator | Name           | Description                            | Example |
| -------- | -------------- | -------------------------------------- | ------- |
| `+`      | Addition       | Adds together two values               | `x + y` |
| `-`      | Subtraction    | Subtracts one value from another       | `x - y` |
| `*`      | Multiplication | Multiplies two values                  | `x * y` |
| `/`      | Division       | Divides one value by another           | `x / y` |
| `%`      | Modulus        | Returns the division remainder         | `x % y` |
| `++`     | Increment      | Increases the value of a variable by 1 | `++x`   |
| `--`     | Decrement      | Decreases the value of a variable by 1 | `--x`   |
## Prefix and Postfix

The `++` and `--` operators can be written **before** the variable (**prefix**, like `++x`) or **after** it (**postfix**, like `x++`).

On their own, both add 1 to `x`. The difference shows when you use the value in the same statement:

- `++x` increases `x` first, and then uses the new value
- `x++` uses the current value first, and then increases `x`

```c
int x = 5;
int y = ++x;  // x is increased first, then y gets 6
printf("x = %d, y = %d\n", x, y);  // x = 6, y = 6

int a = 5;
int b = a++;  // b gets 5 first, then a is increased
printf("a = %d, b = %d\n", a, b);  // a = 6, b = 5
```

## Assignment Operators

| Operator | Example   | Same As      |
| -------- | --------- | ------------ |
| `=`      | `x = 5`   | `x = 5`      |
| `+=`     | `x += 3`  | `x = x + 3`  |
| `-=`     | `x -= 3`  | `x = x - 3`  |
| `*=`     | `x *= 3`  | `x = x * 3`  |
| `/=`     | `x /= 3`  | `x = x / 3`  |
| `%=`     | `x %= 3`  | `x = x % 3`  |
| `&=`     | `x &= 3`  | `x = x & 3`  |
| `\|=`    | `x \|= 3` | `x = x \| 3` |
| `^=`     | `x ^= 3`  | `x = x ^ 3`  |
| `>>=`    | `x >>= 3` | `x = x >> 3` |
| `<<=`    | `x <<= 3` | `x = x << 3` |

## Comparison Operators

| Operator | Name                     | Example  | Description                                                                 |
| -------- | ------------------------ | -------- | --------------------------------------------------------------------------- |
| `==`     | Equal to                 | `x == y` | Returns 1 if the values are equal                                           |
| `!=`     | Not equal                | `x != y` | Returns 1 if the values are not equal                                       |
| `>`      | Greater than             | `x > y`  | Returns 1 if the first value is greater than the second value               |
| `<`      | Less than                | `x < y`  | Returns 1 if the first value is less than the second value                  |
| `>=`     | Greater than or equal to | `x >= y` | Returns 1 if the first value is greater than, or equal to, the second value |
| `<=`     | Less than or equal to    | `x <= y` | Returns 1 if the first value is less than, or equal to, the second value    |

## Logical Operators

| Operator | Name | Example              | Description                                       |
| -------- | ---- | -------------------- | ------------------------------------------------- |
| `&&`     | AND  | `x > 3 && x < 10`    | Returns 1 if both statements are true             |
| `\|`     | OR   | `x > 3 \| x < 4`     | Returns 1 if one of the statements is true        |
| `!`      | NOT  | `!(x > 3 && x < 10)` | Reverses the result, returns 0 if the result is 1 |

## Operator Precedence

C follows order of operations.

Here are some common operators in C, from highest to lowest priority:
- `()` - Parentheses
- `*`, `/`, `%` - Multiplication, Division, Modulus
- `+`, `-` - Addition, Subtraction
- `>`, `<`, `>=`, `<=` - Comparison
- `==`, `!=` - Equality
- `&&` - Logical AND
- `||` - Logical OR
- `=` - Assignment

# C Booleans

C has a `bool` data type but it is not built in and must be pulled in with the `stdbool.h` header. It is worth noting although they can be defined as `true`/`false` they are stored as `1`/`0` respectively. 

# C If ... Else

Self explanatory really.

## Ternary Operator (`?`)

Example of this would be like the following.

```c
int time = 20;
(time < 18) ? printf("Good day.") : printf("Good evening.");
// This would print `Good Evening.`
```

# C Switch

Similar to `if...else` with the exception of not having to write it and the expression is evaluated once.

```c
switch (expression) {
    case x:
        // code
        break;
    case y:
        // code
        break;
    default:
        // code
}
```

If a `break` isn't specified it will fall through to the next cases whether they are valid to the expression or not until a break is hit or the `switch` ends.

# C While Loop

Self-explanatory.

## C For Loop

```c
for (statement 1; statement 2; statement 3;) {
    // code
}
```

**Statement 1** is executed (one time) before the execution of the code block.

**Statement 2** defines the condition for executing the code block.

**Statement 3** is executed (every time) after the code block has been executed.

```c  
for (int i = 0; i < 5; i++) {  
  printf("%d\n", i);  
}
```

# C Break/Continue

`break` will end the loop.

`continue` will skip all code and move to the next iteration of the loop.

# C Arrays

Arrays are used to store multiple values in a single variable instead of declaring separate variables for each value.

Array elements are accessed by index with `0` being the starting index.

```c
int myNumbers[] = {25, 30, 40, 100}
```

Arrays can be declared with a set size

```c
int myNumbers[4]; // Will only allow 4 elements
```

## C Array Size

```c
int myNumbers[] = {10, 25, 50, 75, 100};

printf("%zu", sizeof(myNumbers));  // Prints 20 because int is 4 bytes long
```

Proper way to get the size.

```c
int myNumbers[] = {10, 25, 50, 75, 100};
int length = sizeof(myNumbers) / sizeof(myNumbers[0]);

printf("%d", length);  // Prints 5
```

## C Array Loops

```c
int myNumbers[] = {25, 50, 75, 100};

int length = sizeof(myNumbers) / sizeof(myNumbers[0]);
int i;

for (i = 0; i < length; i++) {
  printf("%d\n", myNumbers[i]);
}
```

## Multi-dimensional Arrays

```c
int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };  
  
printf("%d", matrix[0][2]);  // Outputs 2
```

# C Strings

```c
char greetings[] = "Hellow World!"
```

C does not have a `string` type so `char` arrays must be used instead.

## Null Character

Every C string ends with a `\0` aka the null character thus `sizeof` will return the value including the null character.

## String Functions

Including the `string.h` header will let us use new functions.

`strlen()` is one of these functions.

```c
char alphabet[] = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";  
printf("%zu\n", strlen(alphabet));   // 26  
printf("%zu\n", sizeof(alphabet));   // 27
```

`strcat()` will concatenate two strings together. But the first string must be large enough to store both strings together.

```c
char str1[20] = "Hello ";  
char str2[] = "World!";  
  
// Concatenate str2 to str1 (result is stored in str1)  
strcat(str1, str2);  
  
// Print str1  
printf("%s", str1); // Hello World!
```

`strcpy()` Will copy the first string to the second string.

```c
char str1[20] = "Hello World!";  
char str2[20];  
  
// Copy str1 to str2  
strcpy(str2, str1);  
  
// Print str2  
printf("%s", str2); // Hello World!
```

`strcmp()` will compare the two strings.

```c
char str1[] = "Hello";  
char str2[] = "Hello";  
char str3[] = "Hi";  
  
// Compare str1 and str2, and print the result  
printf("%d\n", strcmp(str1, str2));  // Returns 0 (the strings are equal)  
  
// Compare str1 and str3, and print the result  
printf("%d\n", strcmp(str1, str3));  // Returns -4 (the strings are not equal) different compilers will return this differently thus it should be checked against 0
```

## Character Functions

Like strings, characters have functions as well in `ctype.h`.

| Function    | Returns true if the character is               | Examples      |
| ----------- | ---------------------------------------------- | ------------- |
| `isalpha()` | a letter                                       | `'a'`, `'Z'`  |
| `isdigit()` | a digit                                        | `'0'`, `'7'`  |
| `isalnum()` | a letter or a digit                            | `'a'`, `'7'`  |
| `isupper()` | an uppercase letter                            | `'A'`, `'Z'`  |
| `islower()` | a lowercase letter                             | `'a'`, `'z'`  |
| `isspace()` | white space, like a space, a tab or a new line | `' '`, `'\n'` |

`toupper()` and `tolower()` do what there name implies.

## C Arrays of Strings

You cannot set values of strings in arrays with `=` but instead use `strcpy()`

# User Input

`scanf` which will take a format specifier and an address of a variable.

```c
// Create an integer variable that will store the number we get from the user  
int myNum;  
  
// Ask the user to type a number  
printf("Type a number: \n");  
  
// Get and save the number the user types  
scanf("%d", &myNum);  
  
// Output the number the user typed  
printf("Your number is: %d", myNum);
```

Multiple are handled as seen below.

```c
// Create an int and a char variable  
int myNum;  
char myChar;  
  
// Ask the user to type a number AND a character  
printf("Type a number AND a character and press enter: \n");  
  
// Get and save the number AND character the user types  
scanf("%d %c", &myNum, &myChar);  
  
// Print the number  
printf("Your number is: %d\n", myNum);  
  
// Print the character  
printf("Your character is: %c\n", myChar);
```

String Input, memory address is already given by the array itself.

```c
// Create a string  
char firstName[30];  
  
// Ask the user to input some text  
printf("Enter your first name: \n");  
  
// Get and save the text  
scanf("%s", firstName);  
  
// Output the text  
printf("Hello %s", firstName);
```

When working with strings, we often use the `fgets()` function to **read a line of text**. Note that you must include the following arguments: the name of the string variable, `sizeof`(`string_name`), and `stdin` (standard input, which is usually the keyboard):

```c
char fullName[30];  
  
printf("Type your full name: \n");  
fgets(fullName, sizeof(fullName), stdin);  
  
printf("Hello %s", fullName);  
  
// Type your full name: John Doe  
// Hello John Doe
```

# C Memory Address

When a variable is created in C, its value is stored somewhere in the computer's memory.

The **memory address** is the location of where the variable is stored.

To get the memory address of a variable, use the **reference operator** (`&`), and print it with the `%p` format specifier:

```c
int myAge = 43;  
printf("%p", &myAge); // Outputs 0x7ffe5367e044
```

# C Pointers

Pointers store memory addresses and are dereferenced with an `*` the same way they are defined.

```c
int myAge = 43;     // Variable declaration  
int* ptr = &myAge;  // Pointer declaration  
  
// Reference: Output the memory address of myAge with the pointer (0x7ffe5367e044)  
printf("%p\n", ptr);  
  
// Dereference: Output the value of myAge with the pointer (43)  
printf("%d\n", *ptr);
```

```c
int myAge = 43;     // Variable declaration  
int* ptr = &myAge;  // Pointer declaration  
  
// Change the value of myAge with the pointer  
*ptr = 50;  
  
// Output the new value of myAge (50)  
printf("%d\n", myAge);
```

## Declaring Pointers

There are two ways to declare pointer variables in C:

```c
int* myNum;  
int *myNum;  
```

Both ways do exactly the same thing, so it is up to you which one you use. Just use the same style in all your code.

**Note:** If you declare more than one variable on the same line, the `*` only belongs to the first one. `int* a, b;` creates a pointer named `a`, and a normal `int` named `b`. To create two pointers, write `int *a, *b;`

## Pointer Arithmetic

```c
int myNumbers[3] = {10, 20, 30};  
int *p = myNumbers;  // myNumbers[0]  
  
printf("%d\n", *p); // 10  
p++;           // move to myNumbers[1]  
printf("%d\n", *p); // 20  
p--;           // back to myNumbers[0]  
printf("%d\n", *p); // 10  
  
p += 2;        // jump to myNumbers[2]  
printf("%d\n", *p); // 30
```

Not all pointers move the same way.

When you add `1` to a pointer, it moves forward by the size of the thing it points to - not just by 1 byte.

For example:

- An `int*` pointer moves by the size of an integer (usually 4 bytes).
- A `char*` pointer moves by the size of a character (1 byte).

So if both pointers start at memory address `1000`:

- `int*` → `p + 1` would move to address `1004`
- `char*` → `p + 1` would move to address `1001`

## Common Mistakes to Avoid

- **Using the wrong type:** Remember that pointer movement depends on its type. An `int*` moves in 4-byte steps, but a `char*` moves 1 byte at a time. Mixing them up will point to the wrong memory locations.
- **Uninitialized pointers:** Always make sure a pointer is pointing to something real before you use it. Using a pointer that doesn't point anywhere can crash your program.
- **Going out of bounds:** Never use a pointer to read or change values past the end of an array, or before it starts.

## Pointer to Pointer

```c
int myNum = 10;       // normal variable  
int *ptr = &myNum;    // pointer to int  
int **pptr = &ptr;    // pointer to pointer  
  
printf("myNum = %d\n", myNum);  
printf("*ptr = %d\n", *ptr);  
printf("**pptr = %d\n", **pptr);
```

Here's what happens step by step:
- `myNum` holds the value `10`.
- `ptr` holds the address of `myNum`.
- `pptr` holds the address of `ptr`.
- `*ptr` gives the value of `myNum`.
- `**pptr` also gives the value of `myNum`, by going through both pointers.

# C Function Parameters

```c
returnType functionName(parameter1, parameter2, etc) {
    // code
}
```

Arrays can also be passed to functions.

## C Pass By Reference

When variables are passed by value the receive a copy of the original variable.

```c
void addTen(int x) {  
  x = x + 10;  
}  
  
int main() {  
  int myNum = 5;  
  addTen(myNum);  
  printf("%d\n", myNum); // 5  
  return 0;  
}
```

If a variable is passed by reference (pointer/memory address) then that variable itself will be changed.

# C Scope

A variable created inside a function belongs to the local scope of that function, and they can only be used inside that function. A local variable cannot be used outside the function it belongs to.

Block Scope: A block of code is denoted by `{}` like code used in an `if` statement. Variables created in a block can only be used within the limits of that block.

Global Scope: A variable created outside of a function is called a global variable and belongs to the global scope.

## Function Declaration

```c
void myFunction() { // declaration  
  // the body of the function (definition)  
}
```

A function must be declared before it is called. A function can be declared before it is defined like the example below.

```c
// Function declaration  
void myFunction();  
  
// The main function  
int main() {  
  myFunction();  // call the function  
  return 0;  
}  
  
// Function definition  
void myFunction() {  
  printf("I just got executed!");  
}
```

# Math Functions

`#include <math.h>`

`sqrt(num)`: Get the square root of the passed in `num`. Returns a double.

`ceil(num)`: Rounds a number upwards to its nearest integer, and the `floor(num)` function rounds a number downwards to its nearest integer.

`pow(x, y)`: Returns the value of x to the power of y. 

# C Inline Function

You might see the `inline` keyword, though not needed often as a beginner, `inline` is a small function that asks the compiler to insert the code directly where it is called instead of jumping to it. `static` in relation to functions means the function should be available only in the current file.

# C Function Pointer

A function point works like a normal pointer but instead of pointing to a variable it points to a function. Function pointers are useful when you want to decide which function to run while a program is running.

```c
returnType (*pointerName)(parameterType1, parameterType2, ...);
```

You can assign a function to a pointer in two ways:

```c
ptr = add;  
ptr = &add;
```

Both are the same, because the function's name already represents its address in memory.

Passing a function pointer to another function:

```c
void greetMorning() { printf("Good morning!\n"); }  
void greetEvening() { printf("Good evening!\n"); }  
  
void greet(void (*func)()) {  
  func();  
}  
  
int main() {  
  greet(greetMorning);  
  greet(greetEvening);  
  return 0;  
}
```

## Callback Function

A callback function is a function that is passed as an argument to another function. The receiving function can then call it back whenever it needs to.

# Unions

All variables share the same memory space and it will be the size of the largest member.

# `typedef`

Allows us to simplify the declarations of struct members.

```c
#include <stdio.h>  
  
// Without typedef:  
struct Car {  
  char brand[30];  
  int year;  
};  
  
// With typedef:  
typedef struct {  
  char brand[30];  
  int year;  
} Car;  
  
int main() {  
  struct Car car1 = {"BMW", 1999}; // needs "struct"  
  Car car2 = {"Ford", 1969}; // shorter with typedef  
  
  printf("%s %d\n", car1.brand, car1.year);  
  printf("%s %d\n", car2.brand, car2.year);  
  return 0;  
}
```

```c
#include <stdio.h>  
  
// Operation is a new name for a pointer to a function  
// that takes two int values and returns an int  
typedef int (*Operation)(int, int);  
  
int add(int a, int b) {  
  return a + b;  
}  
  
int multiply(int a, int b) {  
  return a * b;  
}  
  
int main() {  
  Operation op = add;  
  printf("%d\n", op(5, 3)); // 8  
  
  op = multiply;  
  printf("%d\n", op(5, 3)); // 15  
  
  return 0;  
}
```

# Struct Padding

When you create a [struct](https://www.w3schools.com/c/c_structs.php) in C, the compiler may add some extra **bytes of padding** between members.

This is done to make the program run faster on your computer, because most CPUs read data more efficiently when it's **properly aligned** in memory.

You rarely need to worry about this unless you work with low-level memory or file formats.

**In short:** Padding means the compiler sometimes adds empty spaces inside a struct to keep things fast and properly aligned in memory.