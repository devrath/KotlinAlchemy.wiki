## `Comparing two ways of writing a function`
**Both are equal**
_**Normal function**_
```kotlin
fun addTwoNum(x : Int , y :Int) : Int {
    return x+y
}
```
_**Using lamda expression**_: It is a function without a name

```kotlin
{x,y -> x+y }
```

## `There are 2 ways of executing a lamda`
```kotlin
val printName = { println("Welcome to our world") }
printName()
printName.invoke()
```
