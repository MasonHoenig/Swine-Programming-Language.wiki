# Keyword: Return
Return will end the current [function](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Function) and if it isn't a void function, returns the value specified after the [keyword](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Keywords). The [type of value](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Variables) being returned must be the same type as the function. If return is used in a void function, it must be followed by a semicolon.

## Example:
```
function number square(number x) {
     x = x * x;
     return x;
}
```