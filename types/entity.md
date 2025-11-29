Collection: [ghost.ghost](https://github.com/BeanTheAlien/BeanTheAlien.github.io/blob/main/ghost/modules/ghost/ghost.js)

# Overview
The `entity` type is used to declare any value that is not an empty value.\
`Entity` functions similar to the `Object` type in JavaScript.

# Value Restriction
The `entity` type allows any value except `null` or `undefined`.

# Methods
[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/is)
```
is(desire string inst): bool
```
Checks if the target is an instance of the provided instance.\
This is the method version of the `is` keyword.\
Returns a boolean of whether the entity is or is not an instance of the provided instance.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/toString)
```
toString(): string
```
Returns a string version of the target.\
Non-mutating.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/toInt)
```
toInt(): int | NaN
```
Returns an integer version of the target.\
Non-mutating.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/toFloat)
```
toFloat(): float | NaN
```
Returns a double-precision floating-point version of the target.\
Non-mutating.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/toArray)
```
toArray(): array
```
Returns an array version of the target.\
Non-mutating.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/toObject)
```
toObject(): object
```
Returns an object version of the target.\
Non-mutating.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/destroy)
```
destroy(): void
```
Removes the target from addresses it is within. Retains a reference in GhostMemory.\
Future references to the target will return `null`.\
Mutating.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/annihilate)
```
annihilate(): void
```
Removes the target from addresses it is within. Does not retain a reference in GhostMemory.\
Future references to the target will return `null`.\
Mutating.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/format)
```
format.format(desire string pattern): string
```
Returns a formatted version of the target.\
Uses the `ghost.format` sub-module.\
Non-mutating.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/addEvent)
```
addEvent(string name, function exec): void
```
Adds a new event listener to the target.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/remEvent)
```
remEvent(string name, function exec = null? null): void
```
Removes an event listener to the target.\
Should `exec` be null, removes all associated listeners from the given name.

**Deprecated since @v0.0.9. See [alias (directive)](https://github.com/BeanTheAlien/GhostScript/wiki/directives/alias).**\
[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/setNick)
```
setNick(string nick)
```
Applies a nickname to the entity.

[Method reference](https://github.com/BeanTheAlien/GhostScript/wiki/genEquiv)
```
genEquiv(method methodRef): method | null
```
Attempts to generate a method that functions the same as the method reference passed.\
Throws an [InternalJavaScriptError](https://github.com/BeanTheAlien/GhostScript/wiki/InternalJavaScriptError) if generation fails.

# Properties
[Property reference](https://github.com/BeanTheAlien/GhostScript/wiki/type)
```
type: type
```
Returns the `type` of the target.