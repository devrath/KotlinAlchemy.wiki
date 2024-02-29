**code**
```kotlin
val inputNo = arrayOf(1,2,3)

fun main(args: Array<String>) {

    val output = inputNo.reduce { result, item ->
        result + item
    }

   println("Result-> $output")

}
```
**output**
```kotlin
Result-> 6
```