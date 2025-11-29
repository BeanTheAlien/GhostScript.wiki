Collection: [ghost.ghost](https://github.com/BeanThelien/BeanTheAlien.github.io/blob/main/ghost/modules/ghost/ghost.js)

# Overview
The `int` value is a subset of the `number` data type, representing a single-precision 64-bit binary format IEEE 754 value.\
Values denoted with `int` do not preserve decimal places, thus any value assigned to an `int` will be rounded automatically.

# Value Restriction
`int` values can be within -2.147.483.647 - +2.147.483.647.\
Exceeding the bounds will automatically convert the value to the exceeded bound.

# Methods
*Inherits methods from [entity](https://github.com/BeanTheAlien/GhostScript/wiki/entity)*\
[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/round)
```
round(int places = 0): int | float
```
Returns the rounded version of the target. If `places` is specified, returns the target rounded to n decimal places.\
If `places` is [NaN](https://github.com/BeanTheAlien/GhostScript/wiki/NaN), sets `places` to 0.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/floor)
```
floor(): int
```
Returns the rounded number to the lower bound.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/roof)
```
roof(): int
```
Returns the rounded number to the upper bound.\
Note that `ceil` is not defined due to the creator, [@BeanTheAlien](https://github.com/BeanTheAlien), spelling it as 'ciel' and getting errors.

# Properties
*Inherits properties from [entity](https://github.com/BeanTheAlien/GhostScript/wiki/entity)*\
`int` hs no other properties.