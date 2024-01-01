<div align="center">

| `contents` |
| ---------- |
| [`About sealed class in Android`](https://github.com/devrath/KotlinAlchemy/wiki/Sealed-Class#about-sealed-class-in-android) |
| [`Suggesting all possible options of state using sealed class`](https://github.com/devrath/KotlinAlchemy/wiki/Sealed-Class#suggesting-all-possible-options-of-state-using-the-sealed-class) |
| [`Accessing a variable of a sealed class`]() |

</div>


# `About sealed class in Android`
<div align="left">

| `contents` |
| ---------- |
| [`Sealed classes are abstract classes`](https://github.com/devrath/KotlinAlchemy/wiki/sealed-class#sealed-classes-are-abstract-classes) |
| [`All the members of the sealed class must be defined in the same file`](https://github.com/devrath/DroidAndroidKotlinWiki/wiki/sealed-class#all-the-members-of-the-sealed-class-must-be-defined-in-the-same-file) |
| [`A bit of understanding on how classes are different in kotlin compared to java`](https://github.com/devrath/DroidAndroidKotlinWiki/wiki/sealed-class#a-bit-of-understanding-on-how-classes-are-different-in-kotlin-compared-to-java) |
| [`A sealed class can be extended by a normal class`](https://github.com/devrath/DroidAndroidKotlinWiki/wiki/sealed-class#a-sealed-class-can-be-extended-by-a-normal-class) |
| [`Member functions and member variables marked private`](https://github.com/devrath/DroidAndroidKotlinWiki/wiki/sealed-class#member-functions-and-member-variables-marked-private) |
| [`Can we define constants in sealed class`](https://github.com/devrath/DroidAndroidKotlinWiki/wiki/sealed-class#can-we-define-constants-in-sealed-class) |
| [`Can we create a object of sealed class`](https://github.com/devrath/DroidAndroidKotlinWiki/wiki/sealed-class#can-we-create-an-object-of-sealed-class) |

</div>


### `Sealed classes are abstract classes`
There are only abstract methods defined and concrete implementations are defined.
```kotlin
sealed class Animal {
    object Cat : Animal() // We can define a Object classes like this 
    data class Dog(val name: String) : Animal() // We can define data classes like this
}
```
### `All the members of the sealed class must be defined in the same file`
* Here you can observe that we are inheriting `Animal` for `Camel` and `Monkey` but it's defined in the same file. If we try to inherit in another file, it will not work.
* What the `sealed` `modifier` does is, that it is impossible to define another subclass outside the file.
* Because of this, we know the sub-classes of a class by just analyzing a single file.
* In Kotlin, a sealed class is typically defined in a single file. However, you can extend a sealed class with subclasses in different files. Each subclass should be in its own file, and they can be spread across multiple files within the same package.

***`Animal.kt`***
```kotlin
package com.demo.subclasses

sealed class Animal {
    object Cat : Animal() // We can define a Object classes like this
    data class Dog(val name: String) : Animal() // We can define data classes like this
}
object Camel : Animal()
object Monkey : Animal()
```

### `A bit of understanding on how classes are different in kotlin compared to java`
* In `kotlin` classes are `final` by default meaning they cannot be inherited by just extending.
* We need to explicitly make them `open` to be inherited.
* Sealed classes fit between `final` and `open`. This **Final** <-------> `Sealed classes` <-------> **Open**
* So sealed classes help in taking advantage of inheritance but in a limited format.
* This will ensure we don't end up with a massive long inheritance tree and not knowing easily where it's inherited by whom but here all the children are in the same class.

### `A sealed class can be extended by a normal class`
* Earlier we noticed that, If a `sealed class` is inheriting another `sealed class`, it has to be defined in the same file to restrict the hierarchy.
* But say a `normal class`, It can extend the sealed class even outside the file of `sealed class`

**Monkey.kt**
```kotlin
class Monkey : Animal() {
     init {
         println("Initializing the monkey class")
     }
}
```

### `Member functions and member variables marked private`
* If we mark the `member-function` and `member-variable` private, no one outside the sealed class can access it.
* No instance of sealed class also can access it if marked private.

### `Can we define constants in sealed class`
* We can do it by making `companion object` and defining the constants inside.
* We cannot define the constants outside the `companion object`.

```kotlin
sealed class Animal {
    companion object {
        const val color : String = "Red"
        const val age : Int =  50
    }
    //const val height : Int =  50 // -----------> This is not possible
}
```

### `Can we create an object of sealed class`
* We cannot create a object of sealed class
* But we can extend normal class with sealed class and create a object of normal class.

---------------------

# `Suggesting all possible options of state using the sealed class`
### `Suggesting all possible options`
* If we use `when` option, the compiler will recommend all the `options(subclasses)` of the sealed class state.

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val catData = getCats()

        when(catData){
            is Camel -> { /* Some logic */ }
            is Animal.Cat -> { /* Some logic */ }
            is Animal.Dog -> { /* Some logic */ }
            is Monkey -> { /* Some logic */ }
        }

    }

    fun getCats() : Animal {  return Animal.Cat }

}
```

***`Animal.kt: -> Class containing all states`***
```kotlin
package com.demo.subclasses

sealed class Animal {
    object Cat : Animal() // We can define a Object classes like this
    data class Dog(val name: String) : Animal() // We can define data classes like this
}
object Camel : Animal()
object Monkey : Animal()
```

## Representation of all kinds of events

* We can have one file, it can be a class 
* Have a sealed class and the subclasses in that file itself
* Then use it to define the events 

### Here is an example of it

```kotlin
import java.math.BigDecimal

sealed class Payment
data class CashPayment(val amount: BigDecimal, val pointId: Int): Payment()
data class CardPayment(val amount: BigDecimal, val orderId: Int): Payment()
data class BankTransfer(val amount: BigDecimal, val orderId: Int): Payment()

fun process(payment: Payment) {
    when (payment) {
        is CashPayment -> {
            showPaymentInfo(payment.amount, payment.pointId)
        }
        is CardPayment -> {
            moveToCardPaiment(payment.amount, payment.orderId)
        }
        is BankTransfer -> {
            moveToCardPaiment(payment.amount, payment.orderId)
        }
    }
}
```

# `Accessing a variable of a sealed class`
Just like normal class variables you can declare a variable in sealed class and access them

**MainActivity.kt**
```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val monkeyObj = Monkey()
        Log.d("Hello",monkeyObj.colorOfAnimal)
    }

}
```
**Animal.kt**
```kotlin
sealed class Animal {
    init {
        Log.d("Hello","Initializing the animal class")
    }
    val colorOfAnimal = "White" // This is accessible because of open keyword
    object Cat : Animal() // We can define a Object classes like this
    data class Dog(val name: String) : Animal() // We can define data classes like this
}
object Camel : Animal()

class Monkey : Animal() {
     init {
         Log.d("Hello","Initializing the monkey class")
     }
}
```

**Output**
```kotlin
2022-08-09 21:04:35.863 6982-6982/com.droid.democode D/Hello: Initializing the animal class
2022-08-09 21:04:35.863 6982-6982/com.droid.democode D/Hello: Initializing the monkey class
2022-08-09 21:04:35.863 6982-6982/com.droid.democode D/Hello: White
```

