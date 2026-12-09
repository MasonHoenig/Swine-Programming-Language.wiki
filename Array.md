# Data Structure: Array
Arrays store a series of [variables](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Variables) in a single, ordered collection, making them easier to manage and keep track of. Keep two rules in mind when working with arrays:

 - Indexing starts at 0. The first element is at index 0, the second at index 1, and so on.
 - All elements must share the same type. An array can't mix, for example, integers and strings.

## Example:
```
array number odd[5] = [1, 3, 5, 7, 9];
print(odd[2]); // outputs "5"
``` 

One an array has been initialized, you cannot call upon an index outside of the array.
## Example 2:
```
array word bestAnimes[3] = ["Jojo's Bizzare Adventure", "Fullmetal Alchemist", "Code Geass"];
print(bestAnimes[8]); // error: out of bounds
```