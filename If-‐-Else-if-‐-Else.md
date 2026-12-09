# If
An if statement will execute the code in braces if the condition in parenthesis is met. Conditions operate by [comparing](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Comparisons) values or using Boolean expressions.

## Example:
```
if (x < 10) {
     x = x + 10;
}
```
# Else If:
Else if adds an extra condition to an if statement, so a program can choose between more than two paths. It is evaluated only when the if or else if before it was false.
## Example:
```
if (score >= 90) {
    print("Grade: A");
} else if (score >= 80) {
    print("Grade: B");
} else if (score >= 70) {
    print("Grade: C");
} else if (score >= 60) {
    print("Grade: D");
} else {
    print("Grade: F");
```
# Else:
Else is the final block in the if statement. It is only evaluated if all previous conditions were false. If else is evaluated, then the code within it will be executed
## Example:
```
variable word name = "Jon";
if (name == "Bill) {
    print("I know you");
} else {
    print("I don't know you");    // since the name is not bill, the condition above is false and falls into the else
}
```