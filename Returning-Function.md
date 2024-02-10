### `Example:1`
**Output**
```kotlin
Start of Main program
PERFORM FUNCTIONALITY
End of Functionality
End of Main program
```
**Code**
```kotlin
fun main(args: Array<String>) {
   println("Start of Main program")
   displayResult {
       println("End of Functionality")
   }
   println("End of Main program")
}

fun displayResult(endFunction:()->Unit){
    println("PERFORM FUNCTIONALITY")
    endFunction()
}
```