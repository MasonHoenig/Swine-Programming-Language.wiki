# Keyword: Continue
Continue is used to end the current iteration of a [while](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/While) or [for loop](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/For). Unlike [break](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Break), the loop will keep running as long as its conditions are met.

## Example:
```
for (varaible number i = 1; i <= 10; i++) {
     print("\n");
     print(i);
     if (i % 2 == 1) {
          continue; // moves on to next iteration
     }
     print(" is even");
}
```