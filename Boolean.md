A Boolean is a true or false value, stored as 1 or 0 respectively. Booleans can be used to check [if](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/If) a condition is true, or be passed into a [while](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/While) statement as an expression to run for as long as the condition is true.

## Examples:
```
variable bool finalFantasyXisPeak = true;
if (finalFantasyXisPeak) {
     print(“SO TRUE BESTIE!!!”);     // Since the Boolean value is true, the condition in the If statement is always met
} else {
     print(“You have garbage taste”);
} 
```
```
variable number x = 0;
variable number y = 100;
variable bool yIsBigger = y > x;

while (yIsBigger) {
     x = x + 1;     // increments x until it becomes greater than y, then breaks.
}
```