Swine supports addition, subtraction, multiplication, division, and modulo operations. Standard order of operations are used, so operations in parenthesis come first, followed by multiplication and division, then addition and subtraction.

Additionally, floating-point values are defined as [decimal variables](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Decimal). To learn about how integer variables handle decimal places, visit the [number page](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Number). Automatic type conversion is not supported.

## Arithmetic Example:
```
variable number x = 5;
variable number y = 3;
variable number z = 2;
print((x + y) - z); // Outputs 6
```
```
variable number x = 1;
variable decimal y = 3.2;
print(x + y); // invalid - type mismatch
```

## Modulo (%)
Modulo finds the remainder after dividing the first number by the second number.

## Modulo example:
```
variable number x = 4 % 3;
print(x); // Outputs 1 since that is the remainder of 4 divided by 3
```