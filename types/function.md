Collection: [ghost.ghost](https://github.com/BeanThelien/BeanTheAlien.github.io/blob/main/ghost/modules/ghost/ghost.js)

# Overview
Functions are a core part of GhostScript.\
They are sets of reusable code that can accept parameters to modify their own execution.\
Functions are a unique header. See "Calling" to understand calling functions.

# Value Restriction
Functions must be a block statement with a header. See "Format" to understand format.

# Methods
*Inherits methods from [type](https://github.com/BeanTheAlien/GhostScript/wiki/type)*
Methods this type has

# Properties
*Inherits properties from [type](https://github.com/BeanTheAlien/GhostScript/wiki/type)*
Properties this type has

# Modifiers
[Modifier reference](https://github.com/BeanTheAlien/GhostScript/wiki/access)
```
access: public | private
```
Whether this should be publicly or privately accessible.

[Modifier reference](https://github.com/BeanTheAlien/GhostScript/wiki/desire)
```
desire: bool
```
Whether this should try parse the return type, should it not match.

# Calling

# Format
```
access? desire? type? name(params?) {
    body?
}
```
Should `access` not be defined, default `public`.\
Should `desire` not be defined, default `false`.\
Should `type` not be defined, default `entity`.\
`access` should be a `keyword` of `public` or `private`.\
`desire` represents whether the returned result should have the `desire` modifier applied.\
`type` represents the required return type.\
`params` represents the list of parameters the `function` accepts.\
`body` represents what should be executed when this `function` is called.