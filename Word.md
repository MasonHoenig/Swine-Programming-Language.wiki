# Variable Type: Word
“Word” is Swine’s equivalent of “string”. It stores the value of a series of characters and these characters can include letters, numbers, and arithmetic expressions. What sets words apart from other variable types is that when the value is defined, it must be written in between quotation marks.

## Example 1:
```
variable word message = “Hello world”;
```

***

To add more text to an existing word variable, use plus followed by a series of characters in quotation marks.
## Example 2:
```
variable word mood = “I am feeling”;
mood = mood + “ good!”;
print(mood); //The program outputs “I am feeling good!”
```

For users that are experienced with other programming languages, Swine does not have an equivalent to “char”. Instead define a word variable with a value of one character.
