Nodes act as objects that allow for navigation to other nodes. They function similarly to [functions](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Function), supporting [variable declarations](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Variable), [arithmetic operations](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Arithmetic-Operations), [comparisons](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Comparisons), and function invocations. Nodes can connect to and invoke other nodes to control program flow and determine the sequence of execution. Nodes will also include built-in helper methods for node traversal and control. Nodes also support options, which are contained in OptionSets and support a Goto functionallity.

## Node Example:
```
Node House {
        variable number health = 100;
	print(“Welcome to the house choose your path:”);
	if (health > 50) {
		OptionSet {
			Option(“Go to the forest?”) -> Goto Forest;
			Option(“Stay in Castle?”);    //breaks out of OptionSet
		}
	}
}

```

# Helper Methods:
* [OptionSet and Option](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/OptionSet-and-Option)
* [Goto](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Goto)