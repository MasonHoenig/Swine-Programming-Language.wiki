# Data Structure: Array
An array is a collection of elements of a single type, accessed directly by their position (index) in the collection. Two properties to keep in mind:

- Indexing is zero-based. An index is an offset from the start of the array, so the first element is at index 0. An array with n elements has valid indexes 0 through n - 1, and accessing an index outside that range is an error.
- Every element must be of the array's declared type (for example, an array of number can't hold a text value).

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