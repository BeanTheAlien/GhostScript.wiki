Collection: [ghost.ghost](https://github.com/BeanTheAlien/BeanTheAlien.github.io/blob/main/ghost/modules/ghost/ghost.js)

# Overview
The `entity` type is used to declare any value that is not an empty value.\
`Entity` functions similar to the `Object` type in JavaScript.

# Value Restriction
The `entity` type allows any value except `null` or `undefined`.

# Methods
```
is(desire string inst): bool
```
Checks if the target is an instance of the provided instance.\
This is the method version of the `is` keyword.\
Returns a boolean of whether the entity is or is not an instance of the provided instance.

```
toString(): string
```
Returns a string version of the target.\
Non-mutating.

```
toInt(): int | NaN
```
Returns an integer version of the target.\
Non-mutating.

```
toFloat(): float | NaN
```
Returns a double-precision floating-point version of the target.\
Non-mutating.

```
toArray(): array
```
Returns an array version of the target.\
Non-mutating.

```
toObject(): object
```
Returns an object version of the target.\
Non-mutating.

```
destroy(): void
```
Removes the target from addresses it is within. Retains a reference in GhostMemory.\
Future references to the target will return `null`.\
Mutating.

```
annihilate(): void
```
Removes the target from addresses it is within. Does not retain a reference in GhostMemory.\
Future references to the target will return `null`.\
Mutating.

```
format.format(desire string pattern): string
```
Returns a formatted version of the target.\
Uses the `ghost.format` sub-module.\
Non-mutating.

```
addEvent(string name, function exec): void
```
Adds a new event listener to the target.

```
remEvent(string name, function exec = null? null): void
```
Removes an event listener to the target.\
Should `exec` be null, removes all associated listeners from the given name.

**Deprecated since @v0.0.9. See [alias (directive)](https://github.com/BeanTheAlien/GhostScript/wiki/directives/alias.md).**
```
setNick(string nick)
```
Applies a nickname to the entity.

```
genEquiv(method methodRef): method | null
```
Attempts to generate a method that functions the same as the method reference passed.\
Throws an `InternalJavaScriptError` if generation fails.