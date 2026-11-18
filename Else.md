# Keyword: Else
In the event an [if statement's](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/If#keyword-if) condition isn’t met, the code in the braces of an else statement will be executed.

## Example 1:
```
if (x > 0) {
     print(“x is positive”);
} else {
     print(“x is negative”);
}
```

To give an else statement its own condition, add “if” afterwards.
## Example 2:
```
if (x > 0) {
     print(“x is positive”);
} else if (x < 0) {
     print(“x is negative”);
} else {
     print(“x is zero”);
}
```