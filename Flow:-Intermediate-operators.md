<div align="center">

| `Intermediate Operators` |
| ---------- |
| [`Map`]() |
| [`Filter`]() |
| [`Take`]() |

</div>

* **`These operators are executed for every emission of the flow`**
* **`It returns a new and transformed flow`**

# `Map`
<img width="627" alt="Screenshot 2023-12-27 at 6 24 43 PM" src="https://github.com/devrath/DroidAndroidKotlinWiki/assets/1456191/88444863-eed2-4bc8-b165-7c1c8cbd6ad9">

#### `Observation`
* Using the `map-operator` we can convert the form of one type of input into another type
* In the example below, We have converted from `integer` to `String`

#### `Code`
```kotlin
private val flowOfIntegers = flowOf(1, 2, 3, 4, 5)

viewModelScope.launch {
            flowOfIntegers.map {
                it.toString()
            }.collect {
                if(it is String){
                    // Use smart cast to check if it is string
                    println("Received value: -->$it")
                }
            }
}
```

#### `Output`
```kotlin
Received value: -->1
Received value: -->2
Received value: -->3
Received value: -->4
Received value: -->5
```

# `Filter`
<img width="755" alt="Screenshot 2023-12-27 at 6 27 29 PM" src="https://github.com/devrath/DroidAndroidKotlinWiki/assets/1456191/0bbcf9ab-d4e1-48ad-8746-7157912b2a8a">

#### `Observation`
* Here we pass a collection of items but emit only those that pass a predicate test

#### `Code`
```kotlin
        val flowOfIntegers = flowOf(1, 2, 3, 4, 5)

        viewModelScope.launch {
            flowOfIntegers.filter {
                // We use modulus function to check if the number is divisible by 2
                it%2 == 0
            }.collect{
                println("Received value: -->$it")
            }
        }
```

### `Output`
```kotlin
Received value: -->2
Received value: -->4
```

# `Take`