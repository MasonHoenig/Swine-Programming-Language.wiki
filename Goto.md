Goto transfers program execution from the current [Node](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Node) to a specified destination Node. When Goto is invoked, the current Node stops running and control moves to the target Node, which begins executing from its first statement.

## Example:
```
Option("Open the door") -> Goto Hallway   // if this option is selected, the Hallway node is invoked
```
Note: A node that is called by Goto must be defined within the scope, otherwise an unknown token exception is thrown.