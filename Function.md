# Function Declaration and Invokation
A function is a block of code that can be called many times throughout the code. The accept [variables](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Variables) as arguments that can be used within the functions scope. Every function must be defined with the variable type it will return, or void if it doesn't return anything. 

## Void Functions:
```
function void func(variable number x) {
     print(“The value of x is”);
     print(x);
}
```
## Return Type Functions:
```
function number add(variable number x, variable number y) {
     return x + y;
}
function void Start() {
     variable number a = 5;
     variable number b = 4;
     variable number c = add(a, b);     // c = 9
}
```
# Start Function
The Start Function is the main entry point of a program. It takes zero arguments and is required in every program.
```
function void Start() {
     print("Hello World");
}
```
# Return
The return [keyword](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Keywords) ends the current function and gives control back to the code that called it. In a non-void function, return must be followed by a value, and that value's [type](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Variables) must match the function's declared return type. In a void function, return takes no value and is followed directly by a semicolon.

## Example:
```
function number square(variable number x) {
     x = x * x;
     return x;
}
```
```
function void func(variable number x) {
     x = 4;
     if (x == 5) {
          return;     // no value required
     }
     print("The number is:");
     print("x");
}
```