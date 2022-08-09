## `Defining Sealed classes`

### `Sealed classes are abstract classes`
There are only abstract methods defined and concrete implementations are defined.
```kotlin
sealed class Animal {
    object Cat : Animal() // We can define a Object classes like this 
    data class Dog(val name: String) : Animal() // We can define data classes like this
}
```
### `All the members of the sealed class must be defined in the same file`
Here you can observe that we are inheriting `Animal` for `Camel` and `Monkey` but it's defined in the same file. If we try to inherit in another file, it will not work

***Animal.kt***
```kotlin
package com.demo.subclasses

sealed class Animal {
    object Cat : Animal() // We can define a Object classes like this
    data class Dog(val name: String) : Animal() // We can define data classes like this
}
object Camel : Animal()
object Monkey : Animal()
```
