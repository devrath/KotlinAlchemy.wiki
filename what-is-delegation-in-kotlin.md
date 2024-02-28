<div align="center">

| `𝙲𝙾𝙽𝚃𝙴𝙽𝚃𝚂` |
| ---------- |
| [`What is meant by delegation`](https://github.com/devrath/KotlinAlchemy/wiki/what-is-delegation-in-kotlin#what-is-meant-by-delegation) |
| [`Deligating objects`](https://github.com/devrath/KotlinAlchemy/wiki/what-is-delegation-in-kotlin#deligating-objects) |
| [`Property Deligation`](https://github.com/devrath/KotlinAlchemy/wiki/what-is-delegation-in-kotlin#property-delegation) |
| [`Stop using base activity & use delegation`](https://github.com/devrath/KotlinAlchemy/wiki/what-is-delegation-in-kotlin#deligating-objects) |


</div>


## `What is meant by delegation`
* Delegation is an object-oriented pattern that helps in code reuse without using inheritance.
* Kotlin supports this natively.  


## `Deligating objects`
Delegation in kotlin means, Delegating the responsibility to other objects.

#### `Observation`
* Notice in the place without using the `by` delegation we can observe there is more boiler code present.
* It is handled in Android by using the `by` keyword and as noticed, Significantly the boilerplate code is reduced.

#### `Output`
```kotlin
David is studying
<--------------->
David is studying
```

#### `Code`
```kotlin
fun main(args: Array<String>) {

    val david = David()
    val demoOne = SchoolDemoOne(david)
    val demoTwo = SchoolDemoTwo(david)

    demoOne.studying()
    println("<--------------->")
    demoTwo.studying()

}

/**
 * Studying can perform the action of studying
 */
interface Student {
    fun studying()
}


/**
 * Concrete implementation for a student
 */
class David : Student {
    override fun studying() {
        println("David is studying")
    }
}

/**
 * Delegation done but by not using `By` feature of kotlin
 */
class SchoolDemoOne(
    private val student : Student
): Student{
    override fun studying() {
        student.studying()
    }
}

/**
 * Delegation done but by using `By` feature of kotlin
 * Notice we removed the boilerplate code
 */
class SchoolDemoTwo(
    private val student : Student
): Student by student
```

## `Property delegation`

## `Stop using base activity & use delegation`
