# Keyword: Array
Arrays are used to store a series of [variables](https://github.com/MasonHoenig/Swine-Programming-Language/wiki/Variables) so they're eaiser to keep track of. There are two important things to keep in mind when working with arrays. Firstly, counting indexes starts at 0. Secondly, all variables must be of the same type.

#Example:
```
variable array number odd = [1, 3, 5, 7, 9];
print(odd[2]); // outputs "5"
``` 

One an array has been initialized, you cannot call upon an index outside of the array.
#Example 2:
```
variable array word bestAnimes = ["Jojo's Bizzare Adventure", "Fullmetal Alchemist", "Code Geass"];
print(bestAnimes[8]); // error: out of bounds
```