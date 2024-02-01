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

## `Syntax of lamda expression`
```kotlin
val lamda : (DataType1,DataType2) -> ReturnType = { variable1:DataType1, variable2:DataType2 -> methodBody  }
```
<img width="1189" alt="Screenshot 2024-02-01 at 3 16 53 PM" src="https://github.com/devrath/KotlinAlchemy/assets/1456191/bd0b5e5b-926e-444e-870e-daf535f7bda5">

**`Type:1`**
```kotlin
val lamda = { a:Int , b:Int -> a+b }
```
**`Type:2`**
```kotlin
val lamda : (Int,Int) -> Int = { a,b -> a+b }
```
## `Types of lambda expressions`
```kotlin
    // 1- With Parameters and Return Value
    fun type1() {
        val add1:(Int,Int) -> Int = { a:Int , b:Int -> a+b }
        println(add1(1,2))
    }

    // 2- With Parameters and no return value
    fun type2() {
        val add2 : (Int,Int) -> Unit = { a,b -> println(a+b) }
        add2(1,2)
    }

    // 3- No Parameters but with return value
    fun type3() {
        val add3 : () -> String = { "Hello world" }
        println(add3())
    }

    // 4- No Parameters and no return value
    fun type4() {
        val add4 : () -> Unit = { println("Hello World") }
        add4.invoke()
    }
```



