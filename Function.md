# Keyword: Function
Creates a new function that other functions can call on. They can take variables as arguments to be used inside the function. Every function must be defined with the type of variable it will return, or “void” if it won’t return one. Functions can only be defined outside of other functions.
## Example 1:
```
function void func(number x) {
     print(“The value of x is”);
     print(x);
}
```
## Example 2:
```
function number add(number x, number y) {
     variable number z = x + y
     return z;
}
```