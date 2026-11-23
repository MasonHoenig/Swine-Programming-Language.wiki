# Keyword: Function
Creates a new function that other functions can call on. They can take [variables](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Variables) as arguments to be used inside the function. Every function must be defined with the type of variable it will [return](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Return), or “void” if it won’t return one. Functions can only be defined outside of other functions.
## Example 1:
```
function void func(variable number x) {
     print(“The value of x is”);
     print(x);
}
```
## Example 2:
```
function number add(variable number x, variable number y) {
     variable number z = x + y;
     return z;
}
```