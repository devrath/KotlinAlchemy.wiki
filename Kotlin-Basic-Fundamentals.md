<div align="center">


| | **` Contents in Wiki `** |
| - | ---------------------- |
| `1` | [ **`Using Strings in Kotlin`**](https://github.com/devrath/DroidAndroidKotlinWiki/wiki/Kotlin-Basic-Fundamentals#using-strings-in-kotlin) |
| `2` | [ **`Using comparison operators`**](https://github.com/devrath/DroidAndroidKotlinWiki/wiki/Kotlin-Basic-Fundamentals#using-comparison-operators) |
| `3` | [ **`What is the scope in kotlin`**](https://github.com/devrath/DroidAndroidKotlinWiki/wiki/Kotlin-Basic-Fundamentals#what-is-the-scope-in-kotlin) |
| `4`| [ **`Large tree of condition statements`**]() |
| `5`| [ **`Defining and using Nullable values`**]() |
| `6`| [ **`What are pairs and triplets`**]() |
| `7`| [ **`Using arrays in the code`**]() |
| `8`| [ **`Using list in the code`**]() |
| `9`| [ **`Using Map in the code`**]() |
| `10`| [ **`Using Set in the code`**]() |
| `11`| [ **`Looping mechanisms in kotlin`**]() |
| `12`| [ **`Custom Accessors in kotlin`**]() |
| `13`| [ **`Companion Objects in Kotlin`**]() |
| `14`| [ **`Delegated properties in Kotlin`**]() |
| `18`| [ **`Enum in Kotlin`**]() |

</div>


## `Using Strings in Kotlin`

```kotlin
    fun stringsInKotlin() {
        // Assigning explicitly the data type and then setting a value to it
        // This will always accept only the integer
        var age : Int = 21
        var firstName : String = "Tony"
        // Kotlin can infer the values so that we need not have to explicitly mention them, Meaning datatype , we need not have to add
        var lastName : String = "Stark"
        println("My name is $firstName $lastName and I am $age years old scientist")
        // Appending the variables in the string is reformatting it is called string interpolation
    }
```

## `Using comparison operators`

```kotlin
    fun comparisionOperators() {
        val conditionCheck = 25 > 21
        println("Condition Check Result:-> $conditionCheck")

        var firstValue = Student("Mahesh",22)
        var secondValue = Student("Mahesh",22)

        // DoubleEqual => Check if both variables are equal by value
        val resultValueOne =  firstValue==secondValue
        println("DoubleEqual:-> $resultValueOne")// Result: true

        // TripleEqual => Check if both variables are equal by reference
        val resultValueTwo =  firstValue===secondValue
        println("TripleEqual:-> $resultValueTwo")// Result: false
    }
```

## `What is the scope in kotlin`

### About Scoping
* The scope is the boundary of an operation or a block. 
* Any variable defined in scope is accessible inside the block only but it is not accessible outside the block.
* Scopes are important for performance and code clarity.
* We should not create the variables at the top of the program, cluttering the very beginning of the program.
* We should scope the variable in a relevant part where it is needed.

### Advantage of scoping
* Using scoping the advantage is that, Say if the control of the code does not reach a particular part of the scope. In such a scenario, the memory is not created for the variables inside the scope thus saving the memory needed to create the variables in the first place.


## `Large tree of condition statements`
### Consider the structure

```kotlin
val finalOutput = if( ... )
{
  ...
  //returns String
}else if( ... ){
  ...
  //returns Int
}else if( ... ){
  ...
  //returns Double
}
```

* We can observe that each block returns a different datatype - > The way `kotlin` compiler resolves this is it has an `Any()` type meaning the return type can be any of the types.
* The way the compiler does this is the final result will become the data type of the tree.

### Always define a type in this large nested condition
* This is because, once we define a type while defining the large nested condition, the error will be thrown.
```kotlin
val finalOutput : String = if( ... )
{
  ...
  //returns String 
}else if( ... ){
  ...
  //returns Int | - > Error is thrown
}else if( ... ){
  ...
  //returns Double | - > Error is thrown
}
```