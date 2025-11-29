Collection: [ghost.ghost](https://github.com/BeanThelien/BeanTheAlien.github.io/blob/main/ghost/modules/ghost/ghost.js)

# Overview
The `string` type represents a series of UTF-16 code units.\
Strings can be defined with single or double quotes.

# Value Restriction
Strings can be any value that is wrapped within single or double quotes.

# Methods
*Inherits methods from [entity](https://github.com/BeanTheAlien/GhostScript/wiki/entity)*\
[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/toUpper)
```
toUpper(): string
```
Converts the target to uppercase.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/toLower)
```
toLower(): string
```
Converts the target to lowercase.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/toTitle)
```
toTitle(): string
```
Converts the target to titlecase.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/count)
```
count(desire string delim): int
```
Returns an `int` of how many times the delimiter shows up within the `string`.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/replace)
```
replace(desire string | RegExp old, new, int count = 1): string
```
Replaces the old value with the new value. The `count` parameter specifies the amount of times to replace.\
To replace all occurences, you can use the [replaceAll](https://github.com/BeanTheAlien/GhostScript/wiki/replaceAll) method.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/slice)
```
slice(int start = 0, int end = target.length, int step = 1): string
```
Takes a part of the `string` (from `start` to `end`). If `step` is not 1, takes a character at every nth position.\
If `step` is less than 0 or [NaN](https://github.com/BeanTheAlien/GhostScript/wiki/NaN), set to 1.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/indexOf)
```
indexOf(desire string item, int start = 0, int end = target.length, int occur = 1): int
```
Finds the index position of `item` within the string. If the bounds of `start` and `end` are defined, searches within that area.\
If `occur` is not 1, gets the nth position where `item` is found.\
If `item` is not found, returns -1.\
If `start` is less than 0 or [NaN](https://github.com/BeanTheAlien/GhostScript/wiki/NaN), set to 0.\
If `occur` is less than 1 or [NaN](https://github.com/BeanTheAlien/GhostScript/wiki/NaN), set to 1.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/split)
```
split(desire string delim = ""): array
```
Returns an `array` of each chunk of the `string`, with each chunk being determined by the bounds between each occurence of `delim`.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/has)
```
has(...items): bool
```
Returns whether the `string` includes every item in `items`.

# Properties
*Inherits properties from [entity](https://github.com/BeanTheAlien/GhostScript/wiki/entity)*\
[Property reference](https://github.com/BeanTheAlien/GhostScript/wiki/length)
```
length: int = int
```
Defines the `length` of the target (how many characters are within it).\
Setting it will truncate the `string`. If the new length exceeds the current length, nothing will happen.