<div align="center">
<img width="834" alt="Screenshot 2023-12-24 at 9 44 43 AM" src="https://github.com/devrath/DroidAndroidKotlinWiki/assets/1456191/24837137-98f5-4ccc-aef0-11e12f696155">
</div>



<div align="center">

| **`Contents`** |
| -------------- |
| [**`About pairs & triplets`**](https://github.com/devrath/KotlinAlchemy/wiki/Kotlin-Basics-:-What-are-pairs-and-triplets#about-pairs-and-triplets) |
| [**`Storing in pairs`**](https://github.com/devrath/KotlinAlchemy/wiki/Kotlin-Basics-:-What-are-pairs-and-triplets#storing-in-pairs) |
| [**`Sample of constructing a pair`**](https://github.com/devrath/KotlinAlchemy/wiki/Kotlin-Basics-:-What-are-pairs-and-triplets#sample-of-constructing-a-pair) |
| [**`Sample of destructing a pair`**](https://github.com/devrath/KotlinAlchemy/wiki/Kotlin-Basics-:-What-are-pairs-and-triplets#sample-of-destructing-a-pair) |
| [**`Using Triple`**](https://github.com/devrath/KotlinAlchemy/wiki/Kotlin-Basics-:-What-are-pairs-and-triplets#using-triple) |

</div>

***

## About `pairs` and `triplets`
* They are groups of two to three pieces of data.
* They can represent classes or pieces of data.

***

### Storing in pairs
* This accepts two inputs it can be anything `primitive-type`, `non-primitive-type`, `objects`, `collections` , `etc`..
* So basically there are two parts
* Both parts can be of different type meaning ex: one can be `int` and another can be `string` etc..

### Sample of constructing a pair
```kotlin
private fun initiate() {
        var fullName : Pair<String,String> = Pair("Tony","Stark")
        println("My name is ${fullName.first} ${fullName.second}")

        var studentDetails : Pair<Student,Address> = Pair(Student("Tony","21"),
                                                          Address("HSR layout","Bangalore"))
        println("Super hero name is ${studentDetails.first.name} and from the place ${studentDetails.second.city}")
}
```
### Sample of destructing a pair
```kotlin
private fun initiate() {
        var fullName : Pair<String,String> = Pair("Tony","Stark")
        var (firstName,lastName) = fullName
        println("My name is $firstName $lastName")
}
```

***

### Using Triple
* Using tripe is similar to pair. 
* Only difference is that it can hold three types in its three placeholders.
* Destructing the `triple` is the same as the `pair` mentioned above.

```kotlin
 private fun initiateSecond() {
        var fullName : Triple<String,String,String> = Triple("Tony","Stark","Bangalore")
        var (firstName,lastName,place) = fullName
        println("My name is $firstName $lastName from the place $place")
}
```


