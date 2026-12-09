An Option is a built in helper function, used to display text ([print](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Print)), take user input ([read](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Read)), and invoke [Nodes](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Node). An Option must be contained within an OptionSet; they cannot be called on its own. Within an Option, [Goto](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Goto) may be used to invoke other Nodes. Goto can only be used within an option and may not be called on its own. 

## Example:
An option set can be declared like this:
```
print("You've just landed on a planet. Would you like to: ");
OptionSet {
        Option("Explore the planet") -> Goto Planet;
        Option("Launch immediately") -> Goto Space;
    }
```
This outputs on the console like this: 
```
You've just landed on a planet. Would you like to:
1: Explore the planet
2: Launch immediately
Enter your decision: ___   // waiting for user input
```
